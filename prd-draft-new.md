4 tính năng:
- login (aptos)
- join/queue
- gameplay
- distribution thưởng

chi tiết:
1. login(aptos):
- người đăng nhập bằng ví aptos
- hệ thống sẽ lưu trữ thông tin người chơi trong database
- ví người dùng sẽ dùng để chia thưởng 

2. join/queue
- có màn chờ và hiển thị số ngừoi trong hệ thống
- sau khi đủ người vào game hoặc không ai tham gia nữa, sẽ chia đủ sao cho mỗi phòng 4 người

2. gameplay
- 1 phòng 4 người
- 3 bao lì xì, 1 bom
- random off-chain ra thứ tự của ai đi trước
- mỗi người sẽ assign mình hoặc người khác 1 bao
- mỗi người có 1 phút để chọn
- nếu bỏ, lập tức người bỏ sẽ là người thua
- đến cuối sau khi đã chọn hết:
++ random on-chain qua aptos:randomness để xác định vị trí bom
++ người ở đúng vị trí bom sẽ bị loại
- với ba người còn lại có thể:
++ tiếp tục lượt chơi để loại từng người
++ hoặc tất cả mọi người đều phải đồng ý để chấp nhận chia đều thương
- nếu tiếp tục cho đến cuối, người còn lại sẽ nhận thưởng cao nhất
++ nếu số vòng tối đa để mọi người có thể chơi được là 3 vòng, ít nhất là 1 vòng
- lần lượt qua các vòng, người trúng bom sẽ không tham gia vòng tiếp

3. Chia thưởng
- quỹ trong scm là 200$
- cần xác định trước số phòng chơi để chia đều quỹ cho các phòng:
++ 28 đô, ví dụ 7. phòng tất cả, mỗi phòng 4 người 
++ nếu mọi người dừng lại vòng 1, ngừoi bị loại sẽ được 1 đô an ủi, số tiền thưởng chia đều người còn sống là 3 người (27 / 3 = 9)
++ nếu mọi người dừng lại vòng 2, người bị loại được 2 đô, số tiền thưởng chia đều cho người còn số là 2 là 28 - 1(cho ngừoi loại vòng 1) - 2(cho người loại vòng 2) = 25 / 2 = 12.5 đô
++ nếu mọi người đi đến cuối, người bị lại được 3 đô, số tiền thưởng chia đều cho người thắng là 28 - 1(vòng 1) - 2(vòng 2) - 3(vòng 3) = 22 đô
-> công thức tổng quát cho vấn đề này