Welcome to the GIT_Document wiki!
# I. GIT
GIT là một phần mềm quản lý mã nguồn phân tán. Hiện nay Git trở thành một trong các phần mềm quản lý mã nguồn phổ biến nhất.

Hiện tại có rất nhiều IDE hỗ trợ tích hợp GIT trong đó như Visual studio, Android studio... với giao diện khá thân thiện và dễ sử dụng. Tuy nhiên mình vẫn muốn giới thiệu với các bạn các thao tác với git sử dụng Command line để các bạn hiểu sâu, hiểu rõ hơn về bản chất của git.

Các khái niệm liên quan: 
1. **Repository** (Gọi tắt là Repo)

Repository (nhà kho) hay được gọi tắt là Repo đơn giản là nơi chứa/cơ sở dữ liệu (database) tất cả những thông tin cần thiết để duy trì và quản lý các sửa đổi và lịch sử của dự án.

* Remote repository: Là repository để chia sẻ giữa nhiều người và bố trí trên server chuyên dụng.
* Local repository: Là repository bố trí trên máy của bản thân mình, dành cho một người dùng sử dụng.

Khi muốn công khai nội dung công việc mà bản thân đã làm trên local repository, thì sẽ upload lên remote repository rồi công khai. Thêm nữa, thông qua remote repository cũng có thể lấy về nội dung công việc của người khác.

* Có 2 cách tạo Local Repository mà mình có sẵn: 
> Cách 1: tạo 1 repo hoàn toàn mới.

> Cách 2: sao chép remote repo rồi tạo.

2. **Commit**: 

Là thao tác được thực hiện khi muốn Ghi lại việc thêm/ thay đổi file hay thư mục vào repo.

Khi thực hiện commit, trong repo sẽ tạo ra 1 commit ( hoặc 1 version) đã ghi lại sự khác biệt từ trạng thái đã commit lần trước đến trạng thái commit hiện tại)

Sử dụng commit để thấy được lịch sử thay đổi của 1 nội dung( 1 file, 1 folder...)

> Lưu ý: Khi commit nội dung rõ ràng => tiện cho việc truy suất về sau. Và có giải thích của commit: 
> * Dòng 1: tóm tắt nội dung thay đổi trong commit
> * Dòng 2: dòng trống
> * Dòng 3: lý do đã thay đổi.
3. **Branch**: 
4. **Clone**: 
5. **Push**: 

Push là thao tác đẩy các commit dưới local của nhánh hiện tại lên remote. _Lưu ý trước khi push phải thực hiện fetch (kiểm tra các commit mới trên remote mà nhánh mình chưa có, rồi sau đó pull (lấy về) mới thực hiện push._ **Fetch => Pull => Push**

> git fetch branch_name (ex: git fetch master)

> git pull remote_name branch_name (ex: git pull origin master)

* Push thường (Toàn bộ các commit): _**git push origin branch_name**_

* Force push( thay thế toàn bộ nhánh branch_name trên remote thành nhánh branch_name local, giống hết cả history): _**git push remote_name branch_name -f**_

ex: git push origin master -f => Thực hiện xóa nhánh master trên remote, và đẩy nhánh master ở dưới local lên thay thế

6. **Pull**: 
7. **Merge**: 
8. **Rebase**:
9. **Pull request, Fork**: 
# [II. Cài đặt GIT ](https://github.com/AGirlCode/GIT_Document/wiki/II.-GIT-settings)
# [III. Khởi tạo GIT](https://github.com/AGirlCode/GIT_Document/wiki/III.-GIT-init)
# [IV. GIT Configuration](https://github.com/AGirlCode/GIT_Document/wiki/IV.-GIT-Configuration)
# [V. GIT Branch](https://github.com/AGirlCode/GIT_Document/wiki/V.-GIT-Branch)
# [VI. GIT on the Server](https://github.com/AGirlCode/GIT_Document/wiki/VI.-GIT-on-the-Server)
