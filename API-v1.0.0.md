# API List
## URL v1/accounting/
1. POST `/ocr/upload`
2. GET `/ocr/process_statue/[resultId]`
3. GET `/ocr/result/[resultId]`
4. POST `/voucher/create`
5. GET `/voucher/process_statue/[resultId]`
6. GET `/voucher/result/[resultId]`


## URL v1/dashboard/
1. GET /profit
2. GET /projects/status
3. GET /projects/value


## URL v1 Contract Management
1. GET `/contracts`
2. GET `/contracts?id`
3. GET `/contracts/images?id`
4. POST `/contracts/images`
5. POST `/contracts`
6. PUT `/contracts?id`


## URL v1 Project

### a. projects
> 在 financial report裡面 下拉選單可以用 `/projects` 呼叫既有project
1. GET `/projects`
2. POST `/projects`

### b. main
4. GET `projects/:id/values` (包含 project value, total Revenue, net profit, net project, total expense)
5. GET `projects/:id/cases_count`
6. GET `projects/:id/progress`
7. GET `projects/:id/milestone`
8. GET `projects/:id/sales`
9. GET `projects/:id/worker_rate`

### c. contracts, accounting
10. GET `projects/:id/contracts`
11. GET `projects/:id/event/accounting`  (也許可以和get accounting 合併)
- [x] 12. POST `projects/:id/event/income`
- [x] 13. POST `projects/:id/event/expence`
- [x] 14. POST `projects/event/upload`


### d. management
16. POST `projects/property_management` (Propert不是有一個統一管理的地方)
17. PUT `projects/property_management/:id`

## URL v1 Invoice and Certificate
> 以下兩個為共用invoice和certificate

1. GET `/certificate/:id`
2. GET `/invoice/:id`


## URL v1/setting

1. GET /subject?type=?liquid=
2. POST /subject
3. PUT /subject
4. DELETE /subject
5. GET /tradePartner
6. GET /tradePartnerCode 
7. POST /tradePartner
8. PUT /tradePartner
9. DELETE /tradePartner
10. GET /admin?id=
11. POST /admin
12. PUT /admin
13. DELETE /admin
14. GET /payment
15. POST /payment
16. DELETE /payment
17. GET /subscribe
18. POST /subscribe
19. PUT /subscribe
20. GET /collaborator
21. POST /collaborator
22. PUT /collaborator


## Audit Report
1. GET /audit_reports?region=?page=?limit=?begin=?end=?search=
# Format