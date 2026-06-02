Nguyên nhân gốc rễ: Cấu hình cũ chỉ có 2 quy tắc:
requestMatchers("/").permitAll() → chỉ cho phép truy cập trang chủ mà không cần đăng nhập
anyRequest().authenticated() → mọi request còn lại chỉ yêu cầu đã đăng nhập, không kiểm tra vai trò
Spring Security khớp quy tắc theo thứ tự từ trên xuống. 
Khi user có role USER đăng nhập, request /admin/orders không khớp quy tắc 1, nên rơi vào quy tắc 2 → authenticated() → user đã đăng nhập → cho phép truy cập.
Không có quy tắc nào yêu cầu role ADMIN nên bất kỳ ai đăng nhập đều vào được.