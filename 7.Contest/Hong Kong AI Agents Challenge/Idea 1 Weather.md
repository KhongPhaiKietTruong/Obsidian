
# Autonomous Urban Disaster Intelligence & Response 
## Đặt Vấn Đề 
Hong Kong là khu vực chịu nhiều thiên tai, mặc dù đã có hệ thống dự đoán thời tiết nhưng việc ứng phó, xác định các địa điểm ngập để triển khai giải pháp vẫn còn đang thực hiện thủ công 
```mermaid
graph TD
    A[External Data Sources] --> B[Data Ingestion Layer]

    B --> W[Weather Intelligence Agent]
    B --> D[Disaster Detection Agent]

    W --> E[Evidence Fusion Agent]
    D --> E

    E <--> M[(Shared Urban World Model)]

    M <--> S[Supervisor Agent]

    S <--> I[Impact Analysis Agent]
    S <--> P[Response Planning Agent]
    S <--> R[Resource Allocation Agent]
    S <--> C[Communication Agent]

    I <--> M
    P <--> M
    R <--> M

    K[(Official Guidelines and SOP)] --> P

    P --> V[Safety Validation]
    R --> V
    V --> H[Human Approval]

    H --> C
    H --> T[Response Tasks]

    C --> U[Citizens and Authorities]
    T --> F[Execution Feedback]
    F --> M

    S --> W
    S --> D
```

![[Pasted image 20261206161733.png]]
## What we do 
- dự đoán mưa lớn / bão 
- thông báo về các đường / khu vực bị ngập 
- đề xuất các phương án ứng phó, phân bổ nguồn lực 
- đề xuất các tuyến đường khả thi 
	

## Dataset 

| Nguồn dữ liệu                                                                                                              | Nội dung                                                 |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [HKO Open Data](https://www.hko.gov.hk/en/abouthko/opendata_intro.htm?utm_source=chatgpt.com)                              | Dự báo, lượng mưa, cảnh báo thời tiết                    |
| [Gridded Rainfall Nowcast](https://www.hko.gov.hk/en/abouthko/opendata_intro.htm?utm_source=chatgpt.com)                   | Dự báo phân bố mưa trong 2 giờ tới, cập nhật mỗi 12 phút |
| [DSD Flooding Blackspots](https://data.gov.hk/en-data/dataset/hk-dsd-dsd_psi_1-flooding-blackspots?utm_source=chatgpt.com) | Các vị trí ngập lụt được theo dõi                        |
| [CEDD Landslide Incidents](https://www.ginfo.cedd.gov.hk/geoopendata/eng/Incident.aspx?utm_source=chatgpt.com)             | Vị trí và lịch sử sạt lở                                 |
| [Traffic Speed Map](https://data.gov.hk/en-data/dataset/hk-td-sm_9-speed-map-panels-v2?utm_source=chatgpt.com)             | Tốc độ giao thông, cập nhật mỗi 2 phút                   |
| [DATA.GOV.HK](https://data.gov.hk/en/?utm_source=chatgpt.com)                                                              | Mạng lưới đường bộ và dữ liệu địa lý                     |
| [OpenStreetMap](https://www.openstreetmap.org/?utm_source=chatgpt.com)                                                     | Bản đồ và cấu trúc mạng lưới đường                       |
https://data.gov.hk/en-data/dataset/hk-td-tis_2-traffic-snapshot-images : ảnh camera CTV của 1000 địa điểm ở Hong Kong, dùng để xác định địa điểm ngập lụt 

https://www.td.gov.hk/en/special_news/trafficnews.xml: thông tin sự cố giao thông các tuyến đường