+++
date = '2026-12-08T00:00:00+07:00'
draft = false
title = 'Cắt metrics trên EKS: tiền thì giảm, đến lúc cần dữ liệu cũ thì không còn'
description = "Chuyện mình cắt giảm chi phí Prometheus trên EKS, sau đó mất luôn phần dữ liệu cũ cần dùng, và cách mình sẽ tính toán nếu được làm lại."
author = 'Phạm Tùng Lâm'
authorLink = 'https://www.linkedin.com/in/alexpham15010305'
tags = ['AWS', 'EKS', 'Kubernetes', 'Prometheus', 'Observability', 'Cost Optimization']
categories = ['DevOps', 'AWS', 'Kubernetes']
+++

Có một kiểu tối ưu chi phí mà lúc làm thì ai cũng thấy mình khôn, còn cái giá phải trả thì một thời gian sau mới lộ ra. Mình từng làm đúng như vậy với Prometheus trên EKS: ngồi rà lại chi phí monitoring, thấy metrics là khoản nặng nhất, nên mình bỏ bớt những thứ đang thu thập rồi rút ngắn luôn thời gian lưu.

Chi phí giảm thật, và nếu câu chuyện dừng ở đó thì đây đã là một bài khoe thành tích. Tiếc là về sau, đến lúc cần xem lại dữ liệu cũ thì dữ liệu cũ đã đi theo đợt tiết kiệm hôm nào rồi.

Bài này mình kể lại chỗ mình tính thiếu, kèm cách mình sẽ làm nếu được chọn lại. Anh em nào đang định mở file `values.yaml` ra để "tối ưu một chút" thì đọc trước đã, mất chừng mười phút thôi.

<!--more-->

## Metrics tốn tiền ở đâu?

Prometheus tự host thì không ai gửi hóa đơn tính theo từng metric cả. Tiền nằm rải rác ở RAM, ở node phải to hơn một cỡ để chứa nổi con Prometheus, ở ổ EBS phía sau, nên nhìn vào Cost Explorer rất khó thấy dòng nào ghi rõ "đây là tiền monitoring". Phải chủ động ngồi rà mới ra.

Mà thủ phạm thường là số lượng time series. Một metric gắn thêm label `pod`, thêm `path`, thêm `status` thì không còn là một metric nữa, vì cứ mỗi tổ hợp giá trị lại đẻ ra một series riêng. Trên Kubernetes pod thay nhau sinh ra rồi chết đi suốt ngày, mỗi pod mới lại kéo theo một loạt series mới, thành ra cụm không lớn lắm mà con số vẫn leo lên đều đều.

Histogram còn nặng tay hơn, vì mỗi bucket là một series. Một histogram hai chục bucket, nhân với số pod, nhân tiếp với số endpoint, anh em thử bấm máy tính là hiểu.

## Mình đã cắt những gì

Mình vặn hai chỗ: **thu thập ít đi** và **lưu ngắn lại**.

Lúc đó nghe hợp lý vô cùng. Cái gì không cần thì đừng thu, cái gì cũ rồi thì đừng giữ. Dashboard vẫn chạy, chi phí đi xuống, không có lý do gì để nghi ngờ bản thân.

Cái mình bỏ sót là hai thao tác này trông giống nhau nhưng tác dụng thì khác hẳn:

| | Giảm số series | Rút ngắn retention |
|---|---|---|
| Tiết kiệm chủ yếu | RAM, sau đó tới CPU và đĩa | Đĩa |
| Mất cái gì | Những metric đã bỏ, kể từ lúc bỏ | Lịch sử của **mọi** metric |
| Đổi ý thì sao | Bật lại là có dữ liệu mới | Phần đã xóa coi như xong |

Dòng đầu tiên đáng để ý nhất. Prometheus giữ các series đang hoạt động trong RAM, còn dữ liệu cũ thì đã nằm dưới đĩa, nên rút retention gần như không giúp con Prometheus bớt ngốn RAM. Nếu thứ đang đau là RAM và kích thước node thì vặn retention là vặn nhầm nút.

## Rồi đến lúc cần dữ liệu cũ

Một hệ thống monitoring bình thường được hỏi nhiều nhất là "bây giờ có ổn không?", và câu này thì vài ngày dữ liệu là thừa sức trả lời. Vì vậy sau khi cắt, mình chẳng thấy thiếu gì cả.

Nhưng có một loại câu hỏi khác, ít gặp hơn mà gặp là khó: "trước đây nó có như thế này không?". Muốn trả lời thì phải có cái để so, mà cái để so thì mình đã cho hết hạn. Khác với cấu hình, dữ liệu kiểu này không có lệnh nào để rollback. Tăng retention trở lại thì cũng chỉ là bắt đầu đếm lại từ hôm nay.

Phần khó chịu nhất là cũng chẳng trách ai được, vì Prometheus làm đúng y những gì mình dặn.

## Thứ mình cắt đáng giá bao nhiêu?

Đây là phép tính đáng lẽ phải làm *trước* khi cắt. Công thức nằm ngay trong [tài liệu của Prometheus](https://prometheus.io/docs/prometheus/latest/storage/), và họ cũng nói luôn là trung bình mỗi sample chỉ tốn khoảng 1-2 byte:

```text
dung lượng = thời gian lưu (giây) × số sample mỗi giây × số byte mỗi sample
```

Lấy một ví dụ cho dễ hình dung (số minh họa, không phải số của hệ thống mình làm): 100.000 series, scrape mỗi 30 giây, tính 1,5 byte một sample.

| Thời gian lưu | Dung lượng ước tính |
|---|---|
| 10 ngày | khoảng 4,3 GB |
| 30 ngày | khoảng 13 GB |
| 90 ngày | khoảng 39 GB |

Từ 10 ngày lên 90 ngày, chênh nhau chừng 35 GB. Anh em cứ nhân với giá gp3 ở region mình đang dùng, rồi so với tiền một con node là thấy ngay nên cắt bên nào. Dĩ nhiên cụm vài triệu series thì câu chuyện khác, nhưng khác thế nào cũng phải tính rồi mới biết.

## Nếu làm lại, mình sẽ làm thế này

### 1. Đo trước, cắt sau

Prometheus có sẵn API cho biết metric nào đang chiếm nhiều series nhất. Tên service bên dưới phụ thuộc vào tên release của anh em:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090

# Chạy ở terminal khác
curl -s 'http://localhost:9090/api/v1/status/tsdb?limit=20' \
  | jq '.data.seriesCountByMetricName'
```

Có danh sách rồi thì đối chiếu xem metric nào có dashboard, alert hay recording rule nào đang dùng tới. Những cái đứng đầu bảng mà không ai đụng đến chính là ứng viên sáng giá.

### 2. Xem chart đã cắt sẵn những gì

Nhiều bài hướng dẫn cũ đưa cả một danh sách metric cần drop, nhưng kube-prometheus-stack bây giờ (mình kiểm tra trên bản 94.5.0) đã drop sẵn khá nhiều bucket của API server và metric của cAdvisor. Chép lại nguyên danh sách thì có khi chẳng giảm được mấy.

Chưa kể một cái bẫy: `metricRelabelings` là một list, mà **Helm không gộp list, nó thay luôn cả list**. Thêm đúng một rule của mình vào `kubeApiServer.serviceMonitor.metricRelabelings` là toàn bộ rule mặc định ở đó biến mất, và số series có thể *tăng* sau khi "tối ưu". Muốn thêm thì phải chép cả phần mặc định sang.

### 3. Cắt series trước, rồi mới tính tới retention

Với kube-state-metrics, chặn ngay từ chỗ sinh ra là gọn nhất:

```yaml
# values.yaml của kube-prometheus-stack
kube-state-metrics:
  metricDenylist:
    - ^kube_pod_tolerations$   # ví dụ: chỉ chặn khi chắc chắn không ai dùng

prometheus:
  prometheusSpec:
    retention: 90d
    retentionSize: 80GB        # để dư so với ổ 100Gi bên dưới
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 100Gi
```

Có hai chi tiết nên biết. Mặc định chart chỉ giữ 10 ngày, nên nếu chưa từng đụng tới `retention` thì anh em cũng đang cắt lịch sử mà không hay. Còn khi đặt cả `retention` lẫn `retentionSize`, giới hạn nào chạm trước thì áp dụng trước: ghi 90 ngày mà ổ đĩa chỉ đủ 40 thì thực tế là 40. Cụm đang chạy thì nhớ thêm là sửa dung lượng ở đây không chắc PVC cũ tự nở ra theo.

### 4. Không phải metric nào cũng cần sống lâu

Retention của Prometheus áp dụng cho toàn bộ, không chỉnh riêng từng metric được. Nếu cần giữ cả năm, mình sẽ chọn ra vài tín hiệu thật sự quan trọng (lưu lượng, tỷ lệ lỗi, độ trễ, mức dùng CPU và RAM theo service), gom lại bằng recording rule, rồi `remote_write` riêng nhóm đó sang nơi lưu dài hạn.

Thanos hay Mimir đều làm được, nhưng đó là thêm một hệ thống phải nuôi, nên cụm nhỏ thì cứ nới đĩa trước đã. Cũng đừng trông chờ downsampling giúp tiết kiệm chỗ, vì [chính tài liệu Thanos](https://thanos.io/tip/components/compact.md/) nói là không. Nó sinh ra để query khoảng thời gian dài cho nhanh.

## Trước khi bấm nút cắt

Giờ trước khi giảm bất cứ thứ gì trong monitoring, mình sẽ tự hỏi mấy câu:

- Thứ đang tốn là RAM, đĩa hay node? Nút mình sắp vặn có tác động đúng chỗ đó không?
- Cắt xong tiết kiệm được bao nhiêu, đã tính ra con số chưa?
- Có dashboard, alert hay rule nào đang dùng metric này không?
- Khoảng thời gian xa nhất mà mình có thể phải so sánh là bao lâu: một tuần, một quý, hay cùng kỳ năm ngoái?
- Nếu cắt nhầm thì có lấy lại được không?

Câu cuối là câu mình đã không hỏi. Giảm số series là quyết định mình vẫn sẽ làm lại. Còn rút retention thì lần sau mình sẽ tính cho ra con số đã, vì dữ liệu cũ có cái hay là chẳng ai để ý tới nó, cho đến đúng hôm cần.

---

*Anh em từng cắt nhầm thứ gì trong monitoring chưa? Kể mình nghe qua [LinkedIn](https://www.linkedin.com/in/alexpham15010305) hoặc [email](mailto:phamtunglam.workmail.public@gmail.com), để mình biết là mình không cô đơn.*
