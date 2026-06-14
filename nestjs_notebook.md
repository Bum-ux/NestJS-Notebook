# NestJS Notebook
## Middleware:
* Middleware là một function được gọi trước khi route xử lý. Những function của middleware có quyền truy cập vào những đối tượng request và reponse và cả function next() của middleware trong chu kỳ request+reponse của ứng dụng.
* Những function của middleware có thể thực hiện những nhiệm vụ sau:
    + Thực thi bất kì lệnh nào
    + Làm thay đổi những đối tượng request và reponse
    + Kết thúc vòng chu kỳ request+reponse
    + Gọi function middleware tiếp theo ở trong stack
    + Nếu function middleware gần nhất không kết thúc vòng chu kỳ request-reponse, nó phải gọi hàm next() để chuyền quyền điều khiển tới function middleware tiếp theo. Nếu không, yêu cầu sẽ bị bỏ.
+ Nếu triển khai một middleware Nest tùy chỉnh trong một function, hoặc trong một class cùng với một decorator @Injectable(). Class nên khai báo giao diện NestMiddleware, trong khi function không có bất kì những yêu cầu đặc biệt nào.
+ Nest middleware hoàn toàn hỗ trợ Dependency Injection.
+ Trong decorator @Module() không có chỗ dành cho middleware. Thay vào đó, việc set up được sử dụng phương thức configure() của class module. Những module mà bao gồm middleware phải triển khai giao diện NestModule.
+ MiddlewareConsumer là một helper class. Nó cung cấp một số phương pháp tích hợp sẵn để quản lý middleware. Tất cả chúng có thể đơn giản bị xích trong một fluent style. Phương pháp forRoutes() có thể lấy một chuỗi, nhiều chuỗi, một đối tượng RouteInfo, một controller class và kể cả nhiều controller class. Trong hầu hết các trường hợp thì chúng ta chắc chắn chuyền một danh sách của những controller đã được tách biệt bằng những dấu phẩy. Vậy có thể hiểu MiddlewareConsumer giống như một nơi để giúp cấu hình Middleware.
+ Ở nhiều thời điểm, chúng ta có thể muốn loại trừ những routes nhất định từ việc áp dụng middleware. Việc này có thể dễ dàng đạt được bằng cách sử dụng phương pháp exclude(). Phương pháp exclude()chấp nhận một chuỗi đơn, nhiều chuỗi hoặc một đối tượng RouteInfo để xác nhận những route để loại trừ. Có thể hiểu excluding routes là một phương pháp loại trừ những route không cần thiết điển hình như route công cộng.
+ Function middleware là một cách viết gọn hơn để gọi middleware. Chúng ta có thể gọi middleware chỉ bằng cách gọi một hàm đơn giản và được gọi là function middleware.
+ Để sử dụng được nhiều middleware cùng lúc thì chỉ cần thêm dấu phẩy để phân chia danh sách ở trong phương pháp appy(). Nhưng phải được xếp theo tuần tự.
+ Global middleware là cách gán middleware vào mọi route đã được đăng ký cùng một lúc. Có thể sử dụng phương pháp use() đã được cung cấp bởi InestApplication.

## Exception filters:
* Nest được tích hợp sẵn một exceptions layer, bộ phận này chịu trách trách nhiệm xử lý tất cả exceptions chưa được xử lý trong toàn bộ ứng dụng. Khi một exception không được xử lý bởi application code của bạn, nó sẽ được nắm bắt bởi layer này, sau đó layer này sẽ tự động gửi phản hồi phù hợp và thân thiện với client.
* Handled Exception là khi mình tự bọc nó trong cụm try-catch để trả ra một thông báo error. Khi sử dụng handled exception, NestJS sẽ không can thiệp và mọi lỗi thông báo tới người dùng cũng sẽ được bảo mật do có error. Unhandled Exception là khi chúng ta không sử dụng phương thức try-catch nữa và để NestJS can thiệp. Khi này Exception layer sẽ hoạt động và đóng vai trò như một lớp bảo mật để tránh bị rò rỉ source code tới client.
* Global Exception Filter là phân biệt để thông báo lỗi một cách rõ ràng và có hai kiểu của global exception filter:
    + HttpException: Đây là khi chúng ta dự tính được trước lỗi xảy ra hoặc đề phòng cách dùng ứng dụng sai từ người dùng thì chúng ta sẽ viết trước thông báo lỗi một cách cụ thể để gửi tới client.
    + Unrecognized Exception: Như cái tên thì đây là khi NestJS không thể xác định được lỗi xảy ra hoặc chúng ta không thể biết được một lỗi nằm ngoài dự tính thì unrecognized exception sẽ hoạt động. Thay vì trả về lỗi cụ thể như HttpException thì unrecognized exception sẽ thông báo gửi một lỗi chung chung theo một file JSON mặc định của NestJS là: ``` {"statusCode": 500,"message": "Internal server error"} ```
* Exceptions logging có thể hiểu dùng để ghi lại và gửi cho dev trên server và giúp dev cũng nhìn được lỗi. Theo như mặc định của NestJS thì exception filter không ghi lại những exceptions được tích hợp sẵn như HttpExceptions. NestJS có class IntrinsicException nên có thể phân chia được toàn bộ lỗi theo 2 nhóm:
    + NestJS coi những lỗi được tích hợp sẵn như HttpException là một flow hoàn toàn bình thường của ứng dụng và sẽ không gửi log trên server. Có thể hiểu những lỗi xảy ra bởi người dùng sẽ chỉ được thông báo cho người dùng để người dùng sửa lại và hệ thống vẫn không bị hỏng nên sẽ không logging những lỗi này trên server.
    + Những lỗi bất thường mà làm hệ thống ứng dụng bị hỏng thì sẽ được logging trên server để dev có thể nhìn thấy và sửa ngay lập tức.
Vậy nên có thể hiểu tại sao exception filter lại có exceptions logging là do nếu logging những lỗi do rất nhiều client dùng sai thì dev sẽ không thể tìm được ra lỗi nghiêm trọng, nguy hiểm tới server để mà sửa. Vì thế NestJS chọn giải pháp chỉ logging những lỗi nghiêm trọng gây nguy hiểm tới server lên console của dev còn những lỗi do client thì sẽ không logging ra và trả cục JSON lỗi về client để client tự sửa.
* ArgumentHost có thể hiểu là một đối tượng tiện ích mạnh mẽ. ArgumentsHost có thể hoạt động trong mọi ngữ cảnh hay nói cách khác chúng ta có thể biến đổi thông báo lỗi và hoạt động trên mọi loại giao thức và framework.
* Để có thể bắt được toàn bộ exception chưa được xử lý thì nên bỏ trống danh sách tham số của `@Catch()` decorator. Khi để trống `@Catch` như vậy thì NestJS sẽ hiểu là bất kỳ những lỗi gì kể cả HttpException hay unrecognized thì sẽ đưa hết exception filters để xử lý.

## Pipes:
* Pipe là một một class được chú thích bằng `Injectable()` decorator, triển khai giao diện của PipeTransform.
* Pipe có 2 kiểu dùng điển hình:
    + Chuyển đổi: dùng để biến đổi dữ liệu đầu vào sang dạng mong muốn. Thay vì dùng cách chuyển đổi dữ liệu thủ công ở controller thì chúng ta sẽ dùng pipes để chuyển đổi.
    + Xác thực: Đánh giá dữ liệu đầu vào và nếu hợp lệ thì chỉ cần truyền dữ liệu đó mà không thay đổi. Nếu không thì ném ra một thông báo lỗi tới client.
* Vị trí của pipe đứng sau middleware và trước controller. Ngoài ra Pipes cũng chạy trong vùng exception.
