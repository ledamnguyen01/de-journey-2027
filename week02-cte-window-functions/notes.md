1 Where là dùng để lọc dữ liệu
2 Having dùng để lọc sau khi groupby
3 rownumber() nó đánh số kiểu 1 2 3 4 5 6 7
4 rank() đánh số kiểu 1 2 3 4 4 6 7
5 denserank() đánh số kiểu 1 2 3 4 4 5 6 7
6 NTILE() nó chia cái bảng của mình thành nhiều phần theo 1 thuộc tính nào đó mình lựa chọn ví dụ 1 1 1 2 2 2 3 3 3 cú pháp ntile(n)over(thường dùng order by bên trong này)
7 CTE with nó khá giống subqueri mà để dùng tạm á, các cái sau được from cái trước để dùng luôn cách nhau dấu , thôi không không cần WITH lại
