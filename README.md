# 2025 빅데이터 분석 실습 📊

빅데이터 분석 수업 실습 자료입니다. 아래 명령어를 순서대로 따라하시면 됩니다.

## 📚 실습 파일

- **250923.ipynb**: 선형 회귀 (급여 데이터 분석)
- **251014.ipynb**: 로지스틱 회귀 (광고 구매 예측)
- **251104.ipynb**: 퍼셉트론 구현 (숫자 분류)

---

## 🚀 설치 및 실행 방법

### 1단계: Git 설치 (설치 안 되어 있는 경우)

#### Windows
PowerShell을 **관리자 권한**으로 실행 후:

```powershell
# winget으로 Git 설치
winget install --id Git.Git -e --source winget
```

설치 후 PowerShell을 **재시작**하세요.

#### macOS
터미널에서:

```bash
# Homebrew 설치 (미설치 시)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Git 설치
brew install git
```

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install git -y
```

---

### 2단계: 저장소 복제

원하는 폴더에서 터미널/PowerShell 실행 후:

```bash
git clone https://github.com/kimkibeom2024/2025-Big-Data-Analytics.git
cd 2025-Big-Data-Analytics
```

---

### 3단계: 가상환경 생성 및 활성화

#### Windows (PowerShell)
```powershell
# 가상환경 생성
python -m venv venv

# 가상환경 활성화
.\venv\Scripts\activate

# (선택) 실행 정책 오류 시
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### macOS/Linux
```bash
# 가상환경 생성
python3 -m venv venv

# 가상환경 활성화
source venv/bin/activate
```

---

### 4단계: 필수 패키지 설치

```bash
# pip 업그레이드
pip install --upgrade pip

# 패키지 설치
pip install -r requirements.txt
```

---

### 5단계: Jupyter 커널 등록

```bash
python -m ipykernel install --user --name=venv --display-name="Python (venv)"
```

---

### 6단계: Jupyter Notebook 실행

#### 방법 1: Jupyter Notebook
```bash
jupyter notebook
```
→ 브라우저가 자동으로 열립니다

#### 방법 2: VS Code 사용
1. VS Code 설치: https://code.visualstudio.com/
2. Python Extension 설치
3. VS Code에서 폴더 열기 (`File` → `Open Folder`)
4. `.ipynb` 파일 클릭
5. 우측 상단 **"커널 선택"** → **"Python (venv)"** 선택
6. 셀 실행 (`Shift + Enter`)

---

## ⚠️ 문제 해결

### Git 명령어가 인식되지 않는 경우
- Windows: PowerShell을 **재시작**하세요
- 그래도 안 되면 컴퓨터를 **재부팅**하세요

### 가상환경 활성화 오류 (Windows)
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 커널이 연결되지 않는 경우
```bash
# 가상환경 활성화 확인
.\venv\Scripts\activate  # Windows
source venv/bin/activate  # Mac/Linux

# 커널 재등록
python -m ipykernel install --user --name=venv --display-name="Python (venv)"
```

→ VS Code를 **재시작**하고 커널을 다시 선택하세요

### 패키지 설치 오류
```bash
# pip 업그레이드
python -m pip install --upgrade pip

# requirements.txt 없이 수동 설치
pip install jupyter numpy matplotlib pandas scikit-learn ipykernel
```

---

## 📂 폴더 구조

```
2025-Big-Data-Analytics/
├── 250923.ipynb              # 선형 회귀 실습
├── 251014.ipynb              # 로지스틱 회귀 실습
├── 251104.ipynb              # 퍼셉트론 실습
├── datasets/
│   ├── Salary_Data.csv       # 급여 데이터
│   └── Social_Network_Ads.csv # 광고 데이터
├── requirements.txt          # 필수 패키지
└── README.md                 # 이 파일
```

---

## 💡 빠른 시작 (전체 명령어 모음)

### Windows
```powershell
# 1. Git 설치 (관리자 권한 PowerShell)
winget install --id Git.Git -e --source winget

# PowerShell 재시작 후

# 2. 저장소 복제
git clone https://github.com/kimkibeom2024/2025-Big-Data-Analytics.git
cd 2025-Big-Data-Analytics

# 3. 가상환경 설정
python -m venv venv
.\venv\Scripts\activate

# 4. 패키지 설치
pip install --upgrade pip
pip install -r requirements.txt

# 5. 커널 등록
python -m ipykernel install --user --name=venv --display-name="Python (venv)"

# 6. Jupyter 실행
jupyter notebook
```

### macOS/Linux
```bash
# 1. Git 설치 (macOS - Homebrew)
brew install git

# 또는 Linux (Ubuntu/Debian)
sudo apt update && sudo apt install git -y

# 2. 저장소 복제
git clone https://github.com/kimkibeom2024/2025-Big-Data-Analytics.git
cd 2025-Big-Data-Analytics

# 3. 가상환경 설정
python3 -m venv venv
source venv/bin/activate

# 4. 패키지 설치
pip install --upgrade pip
pip install -r requirements.txt

# 5. 커널 등록
python -m ipykernel install --user --name=venv --display-name="Python (venv)"

# 6. Jupyter 실행
jupyter notebook
```

---

## 📝 실습 순서

1. **250923.ipynb** - 선형 회귀 기초
2. **251014.ipynb** - 로지스틱 회귀
3. **251104.ipynb** - 퍼셉트론 구현

각 노트북을 열고 위에서부터 순서대로 셀을 실행하세요 (`Shift + Enter`)

---

## 🆘 도움이 필요하신가요?

- GitHub Issues에 질문 남기기
- 강사에게 문의

---

**Good Luck! 🎓**
