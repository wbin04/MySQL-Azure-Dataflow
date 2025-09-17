
# Real-Time MySQL to Azure Data Flow

## 1. Tổng quan  
Dự án này xây dựng một **real-time data pipeline** nhằm thu thập và xử lý mọi thay đổi dữ liệu từ **MySQL** qua cơ chế **Change Data Capture (CDC)**, truyền qua **Apache Kafka** và **Spark Structured Streaming**, sau đó lưu trữ tại **Azure Data Lake** và **Azure SQL Data Warehouse**.  

### Mục tiêu chính  
- **Change Data Capture (CDC):** Tự động ghi nhận *INSERT, UPDATE, DELETE* từ MySQL với độ trễ tối thiểu, không ảnh hưởng hiệu năng hệ thống nguồn.  
- **Streaming Processing:** Xử lý dữ liệu dạng **streaming** với **low-latency** để phục vụ phân tích tức thời.  
- **Decoupled Architecture:** Kiến trúc tách rời, cho phép mở rộng hoặc nâng cấp từng thành phần dễ dàng.  
- **Automation:** Toàn bộ pipeline được **container hóa bằng Docker** và **orchestrate** với **Apache Airflow** để giảm thiểu thao tác thủ công.  

---

## 2. Luồng Dữ liệu (Data Flow)  

```
MySQL (Source Database)
        │
        ▼
Debezium (Kafka Connect) - Change Data Capture (CDC)
        │
        ▼
Apache Kafka - Message Broker (Streaming Buffer)
        │
        ▼
Spark Structured Streaming - Processing & Transformation
        │
        ▼
Azure Data Lake Storage (Landing Zone - Parquet)
        │
        ▼
Azure SQL Data Warehouse (Analytics & BI)
```

**Ý nghĩa các thành phần:**  
- **MySQL:** Nơi phát sinh thay đổi dữ liệu gốc.  
- **Debezium (Kafka Connect):** Theo dõi binary log, phát hiện thay đổi và gửi sự kiện JSON vào Kafka.  
- **Apache Kafka:** Lưu trữ dữ liệu streaming theo cơ chế phân vùng, đảm bảo **durability & ordering**.  
- **Spark Structured Streaming:** Xử lý dữ liệu **real-time**, bao gồm **cleaning, transformation, enrichment**.  
- **Azure Data Lake Storage:** Lưu dữ liệu dạng **Parquet** tối ưu cho phân tích.  
- **Azure SQL Data Warehouse:** Kho dữ liệu cuối để phục vụ **BI & Analytics**.  

---

## 3. Tech Stack  

| Thành phần                     | Công nghệ                                  |
|-------------------------------|-------------------------------------------|
| **Source Database**            | MySQL 8.x                                  |
| **Change Data Capture (CDC)**  | Debezium (Kafka Connect)                   |
| **Message Broker**              | Apache Kafka                               |
| **Streaming Processing**        | Apache Spark (Structured Streaming)        |
| **Storage & Data Warehouse**    | Azure Data Lake Gen2, Azure SQL Database    |
| **Orchestration**               | Apache Airflow                             |
| **Containerization**            | Docker, Docker Compose                     |

---

## 4. Quy trình Xử lý Chi Tiết  

1. **Capture (CDC)**  
   - Debezium kết nối MySQL, đọc **binary log** để phát hiện mọi thay đổi.  
   - Mỗi thay đổi → **event JSON** gửi đến Kafka Topic.  

2. **Ingest**  
   - Apache Kafka lưu trữ **event streaming** với khả năng **replay, fault-tolerance, scalability**.  

3. **Process & Transform**  
   - **Spark Structured Streaming** lắng nghe Kafka Topic, thực hiện:  
     - **Data Cleaning**: Loại bỏ null, chuẩn hóa dữ liệu.  
     - **Data Transformation**: Định dạng, tách cột, đổi schema.  
     - **Data Enrichment**: Kết hợp với nguồn dữ liệu phụ trợ (nếu cần).  
   - Dữ liệu đã xử lý → **Azure Data Lake** dưới dạng **Parquet**.  

4. **Load**  
   - **Apache Airflow** điều phối job Spark Batch định kỳ.  
   - Nạp dữ liệu mới từ Data Lake vào **Azure SQL Data Warehouse** theo **incremental load**.  

---

## 5. Tình trạng Dự án  

Hiện tại, dự án đang trong giai đoạn **tìm hiểu, nghiên cứu và phát triển**. Toàn bộ source code, tài liệu kiến trúc và hướng dẫn triển khai sẽ được **công khai** sau khi dự án hoàn thiện, đảm bảo chất lượng và khả năng mở rộng cho các nhu cầu thực tế.  

