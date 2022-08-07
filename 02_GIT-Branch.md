## 🛠 브랜치는 이렇게 구성해요!
- `main`: 서비스 배포용도의 브랜치
- `dev`: 배포 전, 모든 feature 브랜치 병합 및 테스트용도의 브랜치
- `feature/#issuenumber_issuetitle`: github issue 넘버로 기능 구현

    > 예시: `feature/#3_ButtonComponent`


## ⚙️ 브랜치는 이렇게 관리해요!
1. `dev` 브랜치 `pull`
2. `dev`에서 issue명으로 브랜치 생성 및 `checkout`
3. 기능 구현 및 개발
4. 해당 `issue` 브랜치 `push`
5. `dev` 브랜치로 `checkout`
6. `dev` 브랜치로 해당 `issue` 브랜치 `merge`
7. `dev` 브랜치에서 기능 테스트 및 정상 동작 확인
8. `dev` 브랜치 `push`
9. `main` 브랜치로 `checkout`
10. `main` 브랜치로 `dev` 브랜치 `merge`
11. `main` 브랜치에서 기능 테스트 및 정상 동작 확인
12. `main` 브랜치 `push`