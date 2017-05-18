# ElasticSearch 

## ElasticSearch là gì?
* Là công cụ tìm kiếm, phân tích văn bản.
* Khả năng mở rộng cao
* Nó cho phép bạn lưu trữ, tìm kiếm và phân tích khối lượng lớn dữ liệu một cách nhanh chóng và trong thời gian thực.
* Được xây dựng để hoạt động như một server cloud theo cơ chế của RESTful.
* Có thể tích hợp được với tất cả các ứng dụng sử dụng các loại ngôn ngữ như java, javascript, .net, perl...
### Một số ví dụ áp dụng ElasticSearch:
+ Bạn xây dựng một cữa hàng trực tuyến và cho phép khách hàng có thể tìm kiếm sản phẩm của bạn. Trong trường hợp này bạn có thể sử dụng ElasticSearch để lưu trữ danh mục, thống kê và đưa ra gợi ý tìm kiếm cho người dùng.
+ Bạn muốn thu thập dữ liệu đăng nhập hoặc giao dịch và bạn muốn phân tích và khai thác dữ liệu này để tìm kiếm xu hướng, số liệu thống kê, tổng kết hoặc bất thường. Trong trường hợp này, bạn có thể sử dụng Logstash (một phần của ngăn xếp Elasticsearch / Logstash / Kibana) để thu thập, tổng hợp và phân tích cú pháp dữ liệu của bạn, sau đó LogStash cung cấp dữ liệu này cho Elasticsearch. Khi dữ liệu được tìm thấy trong Elasticsearch, bạn có thể chạy các tìm kiếm và tập hợp để khai thác bất kỳ thông tin nào mà bạn quan tâm.


## ElasticSearch có thể làm được gì?
* Tìm kiếm thông thường.
* Tìm kiếm toàn văn và dữ liệu có cấu trúc.
* Tổng hợp dữ liệu.
* Tìm kiếm theo tọa độ.
* Lưu trữ dữ liệu theo dạng JSON.

## Ưu điểm và nhược điểm của ElasticSearch.
### Ưu điểm
+ Hiệu năng của ElasticSearch rất cao nhờ được phát triển dựa trên lucene một open source có khả năng đánh chỉ mục và tìm kiếm cực khi mạnh cho văn bản.
+ Xắp xếp kết quả truy vấn liên quan tới nhau.
+ Hưu ích để tạo ra số liệu thống kê tổng hợp.
### Nhược điểm
 Không nên sử dụng trong môi trường dữ liệu được ghi thường xuyên.

## Các khái niệm cơ bản trong ElasticSearch.
+ Node: Một server duy nhất chứa một số dữ liệu và tham gia vào quá trình lập chỉ mục và tìm kiếm của cluster.
+ Cluster: Một tập hợp Nodes (servers) chứa tất cả dữ liệu. Cung cấp khả năng lập chỉ mục và tìm kiếm dữ liệu trên tất cả các node.
+ Document: tập hợp các thuộc tính của đối tượng và lưu trữ dưới dạng JSON.
+ Index: tập hợp các document và thuộc tính của document. Index cũng sử dụng khái niệm shard để tăng hiệu năng.
+ Shards: tập các index được biểu diễn theo chiều ngang và chia ra các shard. Mỗi shard sẽ chứa tập document 
+ Type: Một định nghĩa về schema of a Document bên trong một Index (Index có thể có nhiều type).

### So sánh ElasticSearch và cơ sở dữ liệu quan hệ 
![](https://cdn-images-1.medium.com/max/800/1*Nn7HvcGtJFIWpSDgFJqVqA.png)

## Indexing và Searching trong ElasticSearch
+ Indexing:
> Khi lưu trữ document, ES sử dụng inverted index, map các thuật ngữ/từ khóa xuất hiện trong document này tới chính document đó.
![](https://media.licdn.com/mpr/mpr/shrinknp_800_800/AAEAAQAAAAAAAAk6AAAAJDgzMTU0NTRkLWI1NzctNGI4NC1hMDQ1LWUwZGIxYTJiMjc3ZQ.png)
> Khi sử dụng inverted index, nó có thể tìm kiếm thông qua terms như một binary tree (sử dụng thứ tự chữ cái) làm giảm thời gian tìm kiếm.
+ Searching:
> ElasticSearch sử dụng một REST API cho việc tìm kiếm và lưu trữ document. 
![](https://media.licdn.com/mpr/mpr/shrinknp_800_800/AAEAAQAAAAAAAAg8AAAAJDU2MjA0ZWM4LTRmNTYtNDZhNy1hOGY1LTdlMGUxZmY0OWQ0Ng.png)
> Khi bạn gửi một query đến ES cluster, query sẽ nhấn một trong các node và sau đó nó xác định shard nào nên được truy vấn. Sau đó, “query coordinator” node gửi query cho mỗi shard để thực hiện truy vấn song song. Sau khi lần lượt từng node trả lời các truy vấn với các kết quả từng phần, node sẽ merge kết quả và gửi trở lại cho user. Một trong những điều làm cho ES query document rất nhanh chính là nó đã được thực hiện truy vấn song song theo mặc định (đi qua shard).