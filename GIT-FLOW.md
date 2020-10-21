1. Dev:
- pull từ master về
- checkout sang branch feature
- code
- tạo pull-request nhánh feature vào develop

2.DevOps+Reviewer:
- merge pull-request vào develop. 
- Đẩy lên stage server để test nội bộ. 
- Test trên stage ok --> update branch develop lên production.
- Chạy ok trên production một thời gian --> merge develop ở production vào master và đẩy lên repo

NOTE: Trường hợp khẩn cấp: DevOps lên production switch sang branch master 