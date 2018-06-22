### Flow làm việc với GIT trong Android.
1. Dự án có thể chia thành nhiều nhánh, bao gồm master, dev. Có thể có stagging.
2. Các nhánh tính năng được chia ra từ dev, phát triển độc lập, được rebase trước khi merge vào dev
3. Rebase có thể thay đổi lại 1 chút history, hoặc squash lại thành 1 commit duy nhất.
4. Merge có thể là fast-forward hoặc non-fast-forward
5. dev sẽ được merge vào master mỗi khi triển khai. Trường hợp có thêm nhánh stagging, dev sẽ được merge vào stagging, và stagging sẽ được merge vào master.
6. Các nhánh hotfix sẽ được chia ra từ master, sau đó được merge --no-ff vào master và dev
