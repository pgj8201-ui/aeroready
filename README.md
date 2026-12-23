# AeroReady | 팀 프로젝트 시작 템플릿

Cookiecutter Data Science의 데이터 분리 원칙을 참고하여 만든 3인용 간소화 구조입니다. 실제 Cookiecutter를 실행하여 생성한 것은 아닙니다.
교육용 공개 민간 항공 자료의 분석 및 모델 검증 프로젝트이며 실제 운항 승인이나 군사 작전 준비상태를 평가하지 않습니다.

## 1. 최초 1회: PM
GitHub에서 Private 저장소 `aeroready`를 생성합니다. README, .gitignore, License 자동 생성은 선택하지 않습니다.
압축을 풀고 이 폴더에서 터미널을 실행합니다. 아래 YOUR-ID는 자신의 GitHub 사용자명으로 교체합니다.

```bash
git init -b main
git add .
git status
git commit -m "chore: initialize AeroReady project"
git remote add origin https://github.com/YOUR-ID/aeroready.git
git push -u origin main
git branch feature/park
git branch feature/lim
git branch feature/kim
git push origin feature/park feature/lim feature/kim
```

GitHub Settings > Collaborators에서 팀원 두 명을 초대합니다. 초대 수락 후 각자 자신의 브랜치를 사용합니다.
팀원별 데이터 배정은 회의에서 결정하고 docs/team_rules.md에 기록합니다.
가능하면 main에 PR 검토 규칙을 설정합니다. 비공개 저장소에서는 계정 플랜에 따라 보호 기능을 쓸 수 없으므로, 그 경우 팀 규칙으로 직접 push 금지를 유지합니다.

## 2. 팀원 최초 1회
예시는 park입니다. lim, kim은 자기 이름으로 바꿉니다.

```bash
git clone https://github.com/YOUR-ID/aeroready.git
cd aeroready
git switch feature/park
python -m venv .venv
```

YOUR-ID 에는 본인 깃허브 ID를 입력합니다.
가상환경 활성화: macOS/Linux는 `source .venv/bin/activate`, Windows PowerShell은 `.\.venv\Scripts\Activate.ps1`.
이후 `python -m pip install -r requirements.txt`. requirements.txt는 최소 후보 목록이며, 팀이 동일 환경에서 검증한 버전은 이후 확정합니다.

## 3. 작업 시작 및 제출
개인 브랜치에서 작업합니다. 작업 시작 전 변경사항을 저장/커밋한 상태에서 최신 main을 가져옵니다.

```bash
git switch feature/park
git status
git fetch origin
git merge origin/main
# notebook 등 파일을 수정한 후:
git status
git add notebooks/park/park_analysis.ipynb
git commit -m "feat: add analysis notebook"
git push -u origin feature/park
```

GitHub에서 base=main, compare=feature/park인 Pull Request를 만들고, 다른 팀원 또는 PM이 검토한 후 merge합니다.
다시 작업하기 전 개인 브랜치에서 최신 main을 merge합니다. 충돌이 나면 덮어쓰지 말고 파일 담당자와 해결합니다.
PR 병합 후 브랜치를 자동 삭제하지 않도록 하거나, 삭제했다면 최신 main에서 다시 브랜치를 생성합니다.

## 4. 데이터
공유 드라이브에서 승인된 원본을 각자의 data/raw에 복사합니다. 원본 파일은 수정하지 않습니다.
data/interim 및 data/processed는 전처리로 생성합니다. 원본/가공 데이터, 모델 바이너리, 비밀키는 Git에 올리지 않습니다.
data 하위 .gitkeep은 빈 디렉터리 유지용 파일입니다. 데이터 출처와 버전, 다운로드일은 docs/data_manifest.csv에 기록합니다.
분석 결과 중 공개 이용조건에 맞는 작은 집계표·그래프만 검토 후 outputs에 커밋합니다.

## 5. 제출 기준
담당 노트북은 분석 목적, 출처, 전처리, 시각화, 해석, 검증 결과를 포함합니다.
실제 데이터와 교육용 시연 데이터의 구분 및 한계를 기록합니다.
