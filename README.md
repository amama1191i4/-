# -
마음을 읽는 그 왕따와.
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>진실게임</title>
    <meta name="description" content="학교폭력 사건의 진실을 추적하는 인터랙티브 사회고발 게임">
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- 시작 화면 -->
    <section id="startScreen" class="screen active">
        <div class="noise"></div>

        <div class="start-content">
            <p class="warning">CASE FILE 24-071</p>
            <h1>진실게임</h1>
            <p class="subtitle">누구의 말이 진실인가?</p>

            <div class="intro-box">
                <p>
                    한 학생이 학교에서 지속적으로 괴롭힘을 당했다는
                    주장이 제기되었다.
                </p>
                <p>
                    그러나 학교의 공식 입장은 달랐다.
                    "단순한 학생들 사이의 갈등이었다."
                </p>
                <p>
                    당신에게 전달된 것은 사건과 관련된 몇 개의 기록뿐이다.
                </p>
            </div>

            <button id="startButton" class="main-button">
                사건 파일 열기
            </button>

            <p class="small-text">
                ※ 본 게임은 학교폭력의 문제를 다루는 허구의 사회고발 콘텐츠입니다.
            </p>
        </div>
    </section>


    <!-- 메인 게임 -->
    <section id="gameScreen" class="screen">

        <header class="top-bar">
            <div>
                <span class="case-number">CASE 24-071</span>
                <h2>진실게임</h2>
            </div>

            <div class="progress">
                <span id="progressText">0 / 6</span>
                <div class="progress-bar">
                    <div id="progressFill"></div>
                </div>
            </div>
        </header>


        <main class="game-container">

            <section class="case-intro">
                <p class="red-label">INCIDENT REPORT</p>
                <h3>사건 개요</h3>

                <p>
                    2026년 5월 14일.
                    2학년 학생 <strong>서윤아</strong>가
                    수업에 출석하지 않았다.
                </p>

                <p>
                    담임교사는 "개인적인 사정으로 결석했다"고 기록했지만,
                    같은 반 학생들 사이에서는 다른 이야기가 돌고 있었다.
                </p>

                <div class="quote">
                    "그날 교실에서 무슨 일이 있었는지는 아무도
                    제대로 말하지 않는다."
                </div>
            </section>


            <!-- 자료 목록 -->
            <section class="evidence-section">
                <div class="section-title">
                    <span>01</span>
                    <h3>사건 자료</h3>
                </div>

                <p class="description">
                    모든 자료를 확인한 뒤 사건의 진실을 판단하십시오.
                </p>

                <div id="evidenceGrid" class="evidence-grid">
                    <!-- JS에서 생성 -->
                </div>
            </section>


            <!-- 증거 상세 -->
            <section id="evidenceViewer" class="evidence-viewer hidden">

                <div class="viewer-header">
                    <span id="viewerCategory">DOCUMENT</span>
                    <button id="closeViewer">×</button>
                </div>

                <h3 id="viewerTitle"></h3>

                <div id="viewerContent" class="viewer-content"></div>

                <button id="markReadButton" class="secondary-button">
                    자료 확인 완료
                </button>
            </section>


            <!-- 최종 판단 -->
            <section id="decisionSection" class="decision-section locked">

                <div class="section-title">
                    <span>02</span>
                    <h3>최종 판단</h3>
                </div>

                <p id="decisionNotice">
                    모든 사건 자료를 확인해야 최종 판단을 내릴 수 있습니다.
                </p>

                <div id="choices" class="choices">

                    <button class="choice" data-ending="official">
                        <span>01</span>
                        학교 측의 공식 발표를 믿는다.
                    </button>

                    <button class="choice" data-ending="conflict">
                        <span>02</span>
                        학생들 사이의 단순한 갈등이었다고 판단한다.
                    </button>

                    <button class="choice" data-ending="truth">
                        <span>03</span>
                        학교폭력이 조직적으로 은폐되었다고 판단한다.
                    </button>

                    <button class="choice" data-ending="uncertain">
                        <span>04</span>
                        아직 판단할 수 없다.
                    </button>

                </div>
            </section>

        </main>

    </section>


    <!-- 엔딩 -->
    <section id="endingScreen" class="screen">

        <div class="ending-container">

            <p id="endingLabel" class="red-label"></p>

            <h1 id="endingTitle"></h1>

            <div id="endingContent" class="ending-content"></div>

            <div class="final-question">
                <p>그리고 마지막으로 한 가지 질문.</p>

                <strong>
                    "진실은 밝혀지는 것일까,<br>
                    아니면 누군가가 밝혀내야 하는 것일까?"
                </strong>
            </div>

            <button id="restartButton" class="main-button">
                다시 조사하기
            </button>

        </div>

    </section>


    <footer>
        <span>TRUTH GAME</span>
        <span>FICTIONAL CASE</span>
    </footer>

    <script src="script.js"></script>
</body>
</html>
