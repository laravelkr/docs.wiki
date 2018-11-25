- `laravel/docs` repository를 upstream 브랜치로 추가한다
- `git pull upstream` 으로 최신 커밋을 받아온다
- `git reset head~` 로 최신 커밋히스토리만 삭제하여 원문을 변경된 상태로 둔다
- phpstorm 등에서 변경이력만 확인하여 kr 폴더내의 모든 원문 변경사항을 수정한다
- 모든 변경사항에 대한 번역문을 수정한다
- 원문.md 파일의 모든 변경사항을 취소한다
- 다시 git pull upstream으로 최신 변경 사항을 merge 한다
- 번역사항을 커밋한다
- push && pull request 한다

위의 작업은 번역 상태 관리를 위해 한번에 모두 완료해야하며  
원문 branch의 내용을 merge하는 커밋, 해당 변경사항의 번역에 대한 커밋  
2개의 커밋만 히스토리를 남겨야 하며 일괄적으로 매뉴얼 브랜치에 merge 해야한다