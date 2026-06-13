# AI 기반 GitHub 이슈 분석 및 자동 코드 리뷰 파이프라인


[AI 기반 GitHub 이슈 분석 및 자동 코드 리뷰 파이프라인 202310118 이태경.pdf](https://github.com/user-attachments/files/28908882/AI.GitHub.202310118.pdf)

`import os
import re
import json
import requests
from anthropic import Anthropic  # Claude API
import google.generativeai as genai  # Gemini API

# 1. API 키 및 환경 변수 설정
ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY")
GITHUB_TOKEN = os.getenv("GITHUB_TOKEN")

# AI 클라이언트 초기화
claude_client = Anthropic(api_key=ANTHROPIC_API_KEY)
genai.configure(api_key=GEMINI_API_KEY)


# 2. AI 보안 및 윤리 가이드라인 준수 (데이터 익명화 함수)
def anonymize_code(code: str) -> str:
    """
    보안 가이드라인: 프롬프트 전송 전 API Key, Password, IP 등 민감 정보 마스킹
    """
    # API 키 및 패스워드 패턴 마스킹
    code = re.sub(r'(api_key|password|secret|token)\s*=\s*[\'"][^\'"]+[\'"]', r'\1 = "********"', code, flags=re.IGNORECASE)
    # IPv4 주소 마스킹
    code = re.sub(r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}', 'XXX.XXX.XXX.XXX', code)
    return code


# 3. Claude를 활용한 코드 고도화 및 리팩토링 (고급 프롬프트 기법 적용)
def analyze_code_with_claude(code_diff: str) -> str:
    """
    Claude 활용: 장문 처리 및 깊은 논리 추론 역량 사용
    고급 프롬프트 전략: Role-playing, Chain-of-Thought, Few-shot 적용
    """
    clean_code = anonymize_code(code_diff)
    
    # 교수님이 요구한 심화 프롬프트 템플릿화
    system_prompt = (
        "You are a 10-year veteran Senior Software Engineer and Security Auditor.\n"
        "Your task is to review the provided code diff, find bugs, performance bottlenecks, and security vulnerabilities.\n"
        "You must follow the Chain-of-Thought (CoT) process: Step-by-step reasoning before delivering the final code."
    )
    
    user_prompt = f"""
    Below is the code diff to review. 
    
    [Few-shot Example for Output Format]
    - Step-by-step Logic Analysis: <Your reasoning here>
    - Critical Bugs found: <None or description>
    - Refactored Code: <Provide clean, optimized code here>
    
    [Code Diff]
    {clean_code}
    
    Please provide the review strictly adhering to the example format.
    """
    
    response = claude_client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=4000,
        system=system_prompt,
        messages=[{"role": "user", "content": user_prompt}]
    )
    return response.content[0].text


# 4. Gemini를 활용한 멀티모달 분석 및 구글 워크스페이스 연동
def analyze_screenshot_with_gemini(image_path: str, bug_description: str) -> str:
    """
    Gemini 활용: 멀티모달(오류 스크린샷 이미지) 분석 및 실시간 컨텍스트 파악
    """
    # 이미지 파일 로드
    with open(image_path, "rb") as f:
        image_data = f.read()
        
    image_parts = [
        {"mime_type": "image/png", "data": image_data}
    ]
    
    # 이미지 분석 모델 선언 (Gemini 2.5 Flash 혹은 Pro)
    model = genai.GenerativeModel('gemini-2.5-flash')
    
    prompt = f"""
    Analyze this error screenshot captured from the user's issue report.
    Issue description: {bug_description}
    Explain what the visual error indicators (e.g., stack trace, UI crash) mean and how it correlates with the issue.
    """
    
    response = model.generate_content([prompt, image_parts[0]])
    return response.text


# 5. 실무 업무 자동화 파이프라인 (RPA 및 결과 피드백)
def send_review_to_github(repo: str, pr_number: int, review_comment: str):
    """
    GitHub API를 통해 분석된 결과를 Pull Request에 자동으로 코멘트 등록 (업무 자동화)
    """
    url = f"https://api.github.com/repos/{repo}/pulls/{pr_number}/reviews"
    headers = {
        "Authorization": f"token {GITHUB_TOKEN}",
        "Accept": "application/vnd.github.v3+json"
    }
    data = {
        "event": "COMMENT",
        "body": f"### 🤖 AI Automated Code Review Report\n\n{review_comment}"
    }
    
    response = requests.post(url, headers=headers, json=data)
    if response.status_code == 201:
        print("Successfully posted review comment to GitHub PR.")
    else:
        print(f"Failed to post comment: {response.text}")


def export_to_google_workspace(review_data: str):
    """
    RPA 연계: 분석 결과를 Google Workspace Docs/Sheets 템플릿에 자동 기입하는 파이프라인 (의사 코드 시뮬레이션)
    """
    print("Connecting to Google Workspace API...")
    # 실제 구현 시 google-api-python-client를 활용해 Docs/Sheets에 append 함
    print(f"Saving automated report to Google Drive Template...\n[Data Archived]: {review_data[:50]}...")


# 6. 메인 파이프라인 실행 제어
if __name__ == "__main__":
    # GitHub Actions 환경에서 넘어온 임시 가상 데이터 예시
    mock_code_diff = """
    def process_user_data(user_id, input_pass):
        db_conn = connect_db("192.168.1.50", password="super_secret_password123")
        user = db_conn.query(f"SELECT * FROM users WHERE id = '{user_id}'") # SQL Injection Vulnerability
        return user
    """
    
    print("=== [1단계] 데이터 익명화 및 검증 ===")
    # 보안 필터 작동 확인
    print(anonymize_code(mock_code_diff))
    
    print("\n=== [2단계] Claude를 통한 심화 코드 리뷰 진행 ===")
    claude_review = analyze_code_with_claude(mock_code_diff)
    print(claude_review)
    
    print("\n=== [3단계] RPA 자동화 피드백 전송 ===")
    # 가상의 레포지토리와 PR 번호로 전송 시뮬레이션
    export_to_google_workspace(claude_review)
    # send_review_to_github("my-profile/my-repo", 42, claude_review)`
