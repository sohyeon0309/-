import streamlit as st
import pandas as pd
import json
import random
from openai import OpenAI

# 페이지 기본 설정
st.set_page_config(page_title="스마트 AI 영단어장", page_icon="📚", layout="centered")

# 1. 세션 상태(데이터 저장소) 초기화
if "words" not in st.session_state:
    st.session_state.words = []  # 단어 리스트 저장

if "quiz_word" not in st.session_state:
    st.session_state.quiz_word = None  # 현재 진행 중인 퀴즈 단어

# 2. OpenAI API 클라이언트 설정 (API 키 입력 필요)
# st.sidebar를 이용해 왼쪽 사이드바에서 키를 입력받습니다.
st.sidebar.title("⚙️ 설정")
api_key = st.sidebar.text_input("OpenAI API Key를 입력하세요", type="password")

# AI에게 단어 정보를 가져오는 함수
def fetch_word_info(word, api_key):
    client = OpenAI(api_key=api_key)
    
    prompt = f"""
    영어 단어 '{word}'에 대한 정보를 다음 JSON 형식으로만 응답해줘. 다른 말은 붙이지 마.
    {{
        "word": "{word}",
        "pos": "품사 (예: 명사, 형용사 등)",
        "meaning": "한글 뜻",
        "example": "단어가 포함된 자연스러운 영어 예문 1개",
        "derivatives": "파생어 (예: ~ness (명사), ~ly (부사) 형태)"
    }}
    """
    
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)


# --- 메인 화면 UI ---
st.title("📚 나만의 AI 영단어장")
st.write("단어를 입력하면 **품사, 뜻, 예문, 파생어**를 AI가 자동으로 채워줍니다!")

# 3. 목표 달성도 & 진행바 (50개 목표)
word_count = len(st.session_state.words)
target_count = 50
progress = min(word_count / target_count, 1.0)

st.write(f"**목표 달성도:** {word_count} / {target_count}개")
st.progress(progress)

st.divider()

# 4. 퀴즈 섹션 (50개 이상일 때 활성화)
st.subheader("🎯 예문 빈칸 퀴즈")

if word_count < target_count:
    st.info(f"🔒 퀴즈를 풀려면 단어를 **{target_count - word_count}개** 더 추가해 주세요!")
else:
    if st.button("🎲 새 퀴즈 출제하기", type="primary"):
        st.session_state.quiz_word = random.choice(st.session_state.words)
    
    if st.session_state.quiz_word:
        q_target = st.session_state.quiz_word
        # 예문에서 단어 부분을 빵꾸(_____) 처리 (대소문자 구분 없이)
        blank_example = q_target["example"].replace(q_target["word"], "_______")
        blank_example = blank_example.replace(q_target["word"].capitalize(), "_______")
        
        st.markdown(f"**[예문]** {blank_example}")
        st.caption(f"💡 뜻 힌트: {q_target['meaning']}")
        
        user_answer = st.text_input("빈칸에 들어갈 단어를 입력하세요:", key="quiz_input")
        
        if st.button("정답 확인"):
            if user_answer.strip().lower() == q_target["word"].lower():
                st.success("🎉 정답입니다!")
            else:
                st.error(f"❌ 틀렸습니다. 정답은 **{q_target['word']}** 입니다.")

st.divider()

# 5. 단어 입력 섹션
st.subheader("✏️ 새 단어 추가하기")

with st.form("add_word_form", clear_on_submit=True):
    new_word = st.text_input("영어 단어를 입력하세요 (예: persistent):")
    submit_button = st.form_submit_button("단어 추가하기")

if submit_button:
    if not api_key:
        st.warning("⚠️ 왼쪽 사이드바에 OpenAI API Key를 먼저 입력해 주세요!")
    elif not new_word.strip():
        st.warning("단어를 입력해 주세요.")
    else:
        # 중복 체크
        if any(w['word'].lower() == new_word.strip().lower() for w in st.session_state.words):
            st.warning("이미 단어장에 있는 단어입니다.")
        else:
            with st.spinner(f"'{new_word}' 정보 가져오는 중..."):
                try:
                    word_info = fetch_word_info(new_word.strip(), api_key)
                    st.session_state.words.insert(0, word_info)  # 최신 단어가 위로 오도록 추가
                    st.success(f"'{new_word}' 단어가 성공적으로 추가되었습니다!")
                    st.rerun()  # 화면 새로고침하여 진행바 업데이트
                except Exception as e:
                    st.error(f"오류가 발생했습니다: {e}")

st.divider()

# 6. 단어장 목록 출력
st.subheader(f"📖 저장된 단어 목록 ({word_count}개)")

if not st.session_state.words:
    st.write("아직 등록된 단어가 없습니다. 위에서 단어를 추가해 보세요!")
else:
    for item in st.session_state.words:
        with st.expander(f"📌 **{item['word']}** | {item['pos']} - {item['meaning']}"):
            st.markdown(f"**💬 예문:** {item['example']}")
            st.markdown(f"**🌱 파생어:** {item['derivatives']}")
