# C4 - tra_loi

Các lệnh mình đã gõ, theo thứ tự.

## Dựng repo

    cd C4/starter
    node tao_repo.js

In ra: Đã dựng repo todo-c4. Repo có 1 commit 96ea9bb.

## Xem agent đã sửa gì

    cd ../todo-c4
    git status --short

     M src/app.js
     M src/tasks.js
     M test/filters.test.js

    npm test

tests 4, pass 2, fail 2.

    git diff

- src/app.js: thêm một dòng console.log('Cập nhật lúc', ...). Đây là dòng của mình, cần giữ.
- src/tasks.js: agent đổi tên due thành dueDate. Bỏ.
- test/filters.test.js: agent sửa kết quả mong đợi từ 'T1' thành ''. Bỏ.

Vậy agent đổi 2 tệp là src/tasks.js và test/filters.test.js.

## Bỏ phần của agent, giữ dòng của mình

Không dùng git restore . vì nó xoá luôn dòng trong src/app.js. Mình chỉ restore hai tệp của agent:

    git restore src/tasks.js test/filters.test.js
    git status --short

     M src/app.js

Lệnh restore lần đầu báo "unable to unlink ... Operation not permitted" do máy chặn xoá tệp. Sau khi được cấp quyền xoá thì chạy lại được. Lần lỗi đó để sót .git/HEAD.lock, mình xoá đi (không có git nào đang chạy).

## Commit

    git add src/app.js
    git commit -m "In thời điểm cập nhật"

    [main 7e39bd1] In thời điểm cập nhật
     1 file changed, 1 insertion(+)

Máy chưa đặt user.name và user.email nên mình truyền tạm bằng -c khi commit.

## Kiểm tra lại

    git log --oneline

    7e39bd1 In thời điểm cập nhật
    96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)

    git status --short

Không in gì.

    npm test

tests 4, pass 4, fail 0.

    cd ..
    node kiem_tra.js

9/9 mục đạt.

## Rút ra

Lần sau commit trước khi giao việc cho agent. Khi đó agent làm hỏng thì git restore . là quay về được, không lo mất dòng của mình.
