# Voucher
## Connect
- Anna
- Jodie
- Murky

## Diagram
### Add Voucher
> Flow Chart



# Asset
## Connect
- Anna
- Straw
- Murky 
## User Story
1. 列出所有的 asset 列表，它需要
    * 每一個Row 有Acquisition day, type, 財產編號, 財產名稱, 購買金額, 累計折舊, 殘值, 剩餘天數
    - 可以依照type(是不動產、廠房、設備的大科目) 找出asset
    - 可以依照status，也就是資產目前是在 公司內部, 廢棄, 賣出等等狀態
    - 可以用 獲取時間(Acquisition day)篩取範圍
    - 可以用Search 找到 資產(不確定要search的欄位，也許資產編號和名稱？)
    - 可以用Pagination(需要符合`Ipagination` data type) 
    - 可以把asset list 轉成csv?
    - ![image](https://github.com/user-attachments/assets/4a462d95-5255-4f85-9773-f97860f3df04)
    - 可以修改資產狀態  
    - ![image](https://github.com/user-attachments/assets/5b174f40-79a5-4f66-8daa-edb65dc79ed7)
    > Type

    ![image](https://github.com/user-attachments/assets/cd5b1797-b453-452e-8cf9-4787c08827c7)

    > Status

    ![image](https://github.com/user-attachments/assets/c24b25fe-064a-482b-996c-1c76d7f7fce8)


2. 單一一筆Asset呈現
    - 要有 Asset name, Asset 編號, Asset Type會計科目, Acquisition day 獲得時間, Depreciation start date 折舊開始時間, Depreciate method 折舊方法(像是直線法), useful life可使用總時間, purchase price購買金額, currency alias幣種？ , accumulate depreciation 累計折舊, residual value (這裡不是指最後估計可以賣多少錢, 而是指purchase price  - accumulate depreciation), remaining useful life 剩餘使用期間, note, voucherId (購買這個asset的時候的voucher)
    - 可以刪除Asset，但是是軟刪除，就是幫deleteAt 加上timestamp

> [!Warning]
> 刪除Asset 之後，要連同以前和這個Asset有關的所有voucher都要刪掉(或沖轉？)，包含像是購買和折舊

- 
    - ![image](https://github.com/user-attachments/assets/8da4b975-2750-45cf-b002-67c3a1a938f0)
    - 可以修改asset state
    - ![image](https://github.com/user-attachments/assets/57ff2f45-f9e1-460f-b162-550cb6641ac2)

3. Add Asset to voucher
    - 進入到下面這個畫面的方法是在voucher 的欄位中選
    - 可以增加Asset連到voucher(這邊應該坐在vouhcer)
    - ![image](https://github.com/user-attachments/assets/6ec09e2b-cfe2-4933-9dcb-6854916233ea)
    - 增加Asset點下去之後需要增加下面這些值存在database 
    -  也要可以修改asset資訊
    - 另外在New的時候就需要把所有以後的折舊的分錄放在Upcoming Event
    - ![image](https://github.com/user-attachments/assets/a7218ecb-543a-4014-972f-2d5ba1e3ce23)

4. 在 upcoming event裡面，要列出資產未來可能產生的折舊(在新增Asset的時候增加)
    - ![image](https://github.com/user-attachments/assets/f510e24c-1cd2-41e5-800e-b0ee3145b184)