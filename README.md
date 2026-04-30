<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>История падежей | Проект по русскому языку</title>
    <!-- Шрифты и базовые стили -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #faf7f2;
            font-family: 'Inter', sans-serif;
            color: #2c2b28;
            line-height: 1.5;
        }

        /* Основной контейнер */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 2rem 1.5rem;
        }

        /* Карточка / бумажный стиль */
        .paper {
            background: #ffffff;
            border-radius: 24px;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.05), 0 4px 8px rgba(0, 0, 0, 0.02);
            padding: 2rem 2rem 3rem;
            transition: all 0.2s;
        }

        /* Титульная секция */
        .title-block {
            text-align: center;
            margin-bottom: 2.5rem;
            border-bottom: 2px solid #e8e0d3;
            padding-bottom: 1.8rem;
        }

        .school {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #7c6e5d;
            font-weight: 500;
            margin-bottom: 1rem;
        }

        .project-type {
            font-size: 0.85rem;
            background: #f2ede5;
            display: inline-block;
            padding: 0.2rem 1rem;
            border-radius: 40px;
            color: #5e4b3a;
            font-weight: 500;
            margin-bottom: 1rem;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            font-weight: 600;
            color: #3e2c23;
            letter-spacing: -0.01em;
            margin: 0.5rem 0 0.2rem;
        }

        .subhead {
            font-size: 1rem;
            color: #6f5e4e;
            font-style: italic;
            margin-top: 0.25rem;
        }

        /* Информация об авторе и руководителе */
        .info-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            gap: 1.5rem;
            background: #fefaf5;
            padding: 1.2rem 1.8rem;
            border-radius: 20px;
            margin: 1.5rem 0 2rem;
            border: 1px solid #ede3d7;
        }

        .info-card {
            flex: 1;
            min-width: 180px;
        }

        .info-label {
            font-size: 0.75rem;
            text-transform: uppercase;
            font-weight: 600;
            letter-spacing: 1px;
            color: #b28b6f;
            margin-bottom: 0.3rem;
        }

        .info-value {
            font-size: 1.1rem;
            font-weight: 500;
            color: #2b2a27;
        }

        .city-year {
            text-align: right;
            font-size: 0.85rem;
            color: #9a897b;
            margin-top: 1rem;
            border-top: 1px dashed #e2d8ce;
            padding-top: 1rem;
        }

        /* Оглавление (навигация по сайту) */
        .toc {
            background: #f9f5ef;
            border-radius: 20px;
            padding: 1.3rem 1.8rem;
            margin: 2rem 0;
        }

        .toc h3 {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 1rem;
            color: #4c3829;
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }

        .toc ul {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem 1.5rem;
            list-style: none;
        }

        .toc li a {
            text-decoration: none;
            color: #7b5a44;
            font-weight: 500;
            transition: 0.2s;
            border-bottom: 2px solid transparent;
            padding-bottom: 0.2rem;
        }

        .toc li a:hover {
            color: #4f3422;
            border-bottom-color: #c8aa8a;
        }

        /* Основной контент - главы */
        .chapter {
            margin-bottom: 3rem;
            scroll-margin-top: 1.5rem;
        }

        .chapter h2 {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 500;
            color: #3f2b1f;
            border-left: 5px solid #dbbc9b;
            padding-left: 1rem;
            margin-bottom: 1.2rem;
        }

        .chapter h3 {
            font-size: 1.3rem;
            font-weight: 600;
            margin: 1.2rem 0 0.8rem;
            color: #5f4534;
        }

        .chapter p {
            margin-bottom: 1rem;
            font-size: 1rem;
            color: #2d2a27;
        }

        .case-table {
            width: 100%;
            border-collapse: collapse;
            margin: 1.5rem 0;
            background: #fffefc;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 1px 2px rgba(0,0,0,0.03);
        }

        .case-table th {
            background: #ede3d9;
            color: #3b2a1e;
            font-weight: 600;
            padding: 10px 12px;
            text-align: left;
            border-bottom: 1px solid #dad0c4;
        }

        .case-table td {
            padding: 10px 12px;
            border-bottom: 1px solid #f0e6de;
            vertical-align: top;
        }

        .case-table tr:last-child td {
            border-bottom: none;
        }

        .accent-text {
            background: #fef3e8;
            padding: 1rem 1.5rem;
            border-radius: 20px;
            font-style: normal;
            border-left: 6px solid #c6a27a;
            margin: 1.2rem 0;
        }

        .quote {
            font-family: 'Playfair Display', serif;
            font-size: 1rem;
            color: #5e4a39;
        }

        footer {
            margin-top: 3rem;
            text-align: center;
            font-size: 0.8rem;
            color: #ab9b8c;
            border-top: 1px solid #e9dfd5;
            padding-top: 2rem;
        }

        @media (max-width: 700px) {
            .container {
                padding: 1rem;
            }
            .paper {
                padding: 1.3rem;
            }
            h1 {
                font-size: 2rem;
            }
            .chapter h2 {
                font-size: 1.5rem;
            }
            .info-grid {
                flex-direction: column;
                gap: 0.7rem;
            }
            .case-table th, .case-table td {
                font-size: 0.85rem;
                padding: 8px;
            }
        }

        .btn-up {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #dac09f;
            color: white;
            border: none;
            border-radius: 40px;
            padding: 10px 16px;
            font-size: 0.8rem;
            cursor: pointer;
            opacity: 0.7;
            transition: 0.2s;
            font-weight: 500;
            z-index: 99;
        }
        .btn-up:hover {
            opacity: 1;
            background: #b58962;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="paper">
            <!-- Титульная информация из документа -->
            <div class="title-block">
                <div class="school">Муниципальное бюджетное общеобразовательное учреждение<br>«Средняя общеобразовательная школа №194»</div>
                <div class="project-type">Индивидуальный итоговый проект</div>
                <div class="project-type" style="background:#e9dfd5;">Предмет: Русский язык</div>
                <h1>История падежей</h1>
                <div class="subhead">Путь от праславянской системы к современному русскому языку</div>
            </div>

            <!-- Данные об исполнителе и руководителе -->
            <div class="info-grid">
                <div class="info-card">
                    <div class="info-label">Выполнил</div>
                    <div class="info-value">Туракулов Азизбек Бигмирзаевич</div>
                    <div style="font-size:0.85rem; color:#8b755e;">ученик 9 «Д» класса</div>
                </div>
                <div class="info-card">
                    <div class="info-label">Руководитель</div>
                    <div class="info-value">Балуева И. М.</div>
                    <div style="font-size:0.85rem; color:#8b755e;">учитель русского языка и литературы</div>
                </div>
            </div>
            <div class="city-year">Новосибирск — 2026г</div>

            <!-- Оглавление / навигация по проекту -->
            <div class="toc">
                <h3>📖 Содержание исследования</h3>
                <ul>
                    <li><a href="#vvedenie">Введение</a></li>
                    <li><a href="#drevnie">Падежи в древности: индоевропейские корни</a></li>
                    <li><a href="#praslav">Праславянская система падежей</a></li>
                    <li><a href="#drevnerusskij">Древнерусский период</a></li>
                    <li><a href="#sovremennye">Современные падежи: состав и значения</a></li>
                    <li><a href="#upadok">Исчезнувшие падежи</a></li>
                    <li><a href="#znachenie">Значение истории падежей</a></li>
                    <li><a href="#zakl">Заключение & список источников</a></li>
                </ul>
            </div>

            <!-- Глава 1. Введение -->
            <div id="vvedenie" class="chapter">
                <h2>Введение</h2>
                <p>Падежи — это «скелет» любого языка с развитой морфологией. В русском языке мы привыкли к шести падежам, но так было не всегда. За тысячелетия грамматический строй претерпел колоссальные изменения. Наш проект посвящён истории падежей — от древних индоевропейских времён, через праславянский язык, до современной системы, закреплённой в «Российской грамматике» Ломоносова. Мы проследим, какие падежи были утеряны, как менялись окончания и почему русский язык сохранил богатое падежное склонение.</p>
                <div class="accent-text">
                    «Язык есть самая живая, самая обильная и прочная связь, соединяющая отжившие, живущие и будущие поколения народа в одно великое, историческое живое целое». — К. Д. Ушинский
                </div>
            </div>

            <!-- Глава 2. Древние падежи (индоевропейские корни) -->
            <div id="drevnie" class="chapter">
                <h2>Падежи в древности: индоевропейские корни</h2>
                <p>В праиндоевропейском языке — предке большинства европейских и многих азиатских языков — существовало, по реконструкциям лингвистов, от 7 до 9 падежей. Помимо знакомых нам именительного, родительного, дательного, винительного, творительного и предложного (местного), были также <strong>отложительный (аблатив)</strong>, <strong>звательный (вокатив)</strong> и <strong>местный (локатив)</strong>, который впоследствии слился с предложным. Аблатив выражал исходный пункт действия или отделение, например: «выйти из дома». В древнегреческом, санскрите и латыни падежная система была очень развита.</p>
                <p>В праславянский период аблатив и локатив ещё чётко различались, но позже произошли фонетические и семантические слияния. Для русского языка особенно важны изменения в системе склонения.</p>
            </div>

            <!-- Глава 3. Праславянская система -->
            <div id="praslav" class="chapter">
                <h2>Праславянская система падежей</h2>
                <p>Праславянский язык (около VI–VII вв. н.э.) унаследовал от индоевропейского до 8 падежей. К основным шести прибавлялись звательный (обращение) и местный (локатив, который ещё не совпал с предложным). Отложительный падеж (аблатив) к тому времени почти исчез, его функции перешли к родительному с предлогами. Однако в некоторых диалектах ещё сохранялись рудименты аблативных форм.</p>
                <p>Важной чертой праславянской системы были три числа: единственное, двойственное и множественное. Падежные окончания в двойственном числе использовались для парных предметов (глаза, руки, бока). Двойственное число в русском языке утратилось к XIV–XV векам, но его отголоски видны в формах числительных «два, три, четыре» и некоторых остатках (например, «берега» vs «береги»?).</p>
                <div class="accent-text">
                    💡 Реконструированные окончания праславянского в им.п. мн.ч. *-i, *-y легли в основу современных флексий.
                </div>
            </div>

            <!-- Глава 4. Древнерусский период -->
            <div id="drevnerusskij" class="chapter">
                <h2>Древнерусский период (XI–XIV вв.)</h2>
                <p>В древнерусском языке количество падежей постепенно сокращается. Звательный падеж активно употребляется в памятниках: «княже», «отче», «друже». Он использовался для прямого обращения. Местный падеж (локатив) ещё отличался от предложного, но постепенно формы локатива и предложного начали совпадать в результате унификации парадигм. Например, в слове «лес» местный падеж «в лѣсѣ» (где ударение на окончании) сохранил локативные черты, в отличие от предложного «о лѣсѣ». В современном русском различие осталось лишь в некоторых словах: «в лесу́» — местный; «о ле́се» — предложный.</p>
                <p>К XV веку окончательно исчезает двойственное число, звательный падеж выходит из активного употребления (кроме церковнославянских и фольклорных оборотов). В разговорной речи формы звательного падежа заменяются именительным, но эхо звательного слышится в междометиях «Господи», «Боже» или в усечённых формах («Маш», «Саш» — новый звательный, который образовался в XX веке, но это уже другая история).</p>
                <table class="case-table">
                    <thead><tr><th>Падеж (древнерус.)</th><th>Пример (слово «волк»)</th><th>Судьба в современном языке</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Именительный</td><td>вълкъ</td><td>волк</td></tr>
                        <tr><td>Родительный</td><td>вълка</td><td>волка</td></tr>
                        <tr><td>Дательный</td><td>вълку</td><td>волку</td></tr>
                        <tr><td>Винительный</td><td>вълкъ</td><td>волка (одуш.) / волк (неодуш.)</td></tr>
                        <tr><td>Творительный</td><td>вълкомь</td><td>волком</td></tr>
                        <tr><td>Местный (локатив)</td><td>вълцѣ</td><td>слился с предложным: о волке / в волке? (но локатив в лесу)</td></tr>
                        <tr><td>Звательный</td><td>вълче</td><td>исчез, остался в высоком стиле («старче»)</td></tr>
                    </tbody>
                </table>
            </div>

            <!-- Глава 5. Современные падежи: состав и значения -->
            <div id="sovremennye" class="chapter">
                <h2>Современные падежи: состав и значения</h2>
                <p>В современном русском литературном языке выделяется 6 основных падежей. Однако лингвисты (А.А. Зализняк, В.А. Плунгян) отмечают «следы» других падежей: партитив (количественно-отделительный: «чаю» вместо «чая»), местный падеж (локатив второго типа: «в снегу́», «в аэропорту́») и новый звательный («Лен», «мам»). Тем не менее, школьная норма — шесть падежей.</p>
                <h3>Краткая характеристика современных падежей:</h3>
                <table class="case-table">
                    <thead><tr><th>Падеж</th><th>Вспомогательное слово</th><th>Основные значения</th></tr></thead>
                    <tbody>
                        <tr><td>Именительный (Nom)</td><td>есть кто? что?</td><td>субъект действия, подлежащее</td></tr>
                        <tr><td>Родительный (Gen)</td><td>нет кого? чего?</td><td>принадлежность, отсутствие, часть от целого</td></tr>
                        <tr><td>Дательный (Dat)</td><td>рад кому? чему?</td><td>адресат, получатель</td></tr>
                        <tr><td>Винительный (Acc)</td><td>вижу кого? что?</td><td>объект действия</td></tr>
                        <tr><td>Творительный (Ins)</td><td>горжусь кем? чем?</td><td>инструмент, средство, совместность</td></tr>
                        <tr><td>Предложный (Prep)</td><td>думаю о ком? о чём?</td><td>объект речи/мысли, всегда с предлогом</td></tr>
                    </tbody>
                </table>
                <p>Интересно, что предложный падеж происходит от слияния древних местного и предложного. По мнению историков языка, именно утрата локативной парадигмы упростила склонение, но в некоторых контекстах мы продолжаем употреблять архаичную форму местного падежа с ударным окончанием -у́.</p>
            </div>

            <!-- Глава 6. Исчезнувшие падежи и остатки -->
            <div id="upadok" class="chapter">
                <h2>Исчезнувшие падежи: аблатив, вокатив, локатив</h2>
                <p>Наиболее яркий «исчезнувший» падеж — это звательный (вокатив). В старославянском и древнерусском он был нормой: «брате», «сыну», «жено». В современном языке существуют отдельные формы вокатива в восклицаниях («Боже!», «Господи!») и просторечный новый звательный («Вов», «Тань»). Аблатив (отложительный) растворился в родительном падеже с предлогами «из», «от», «с». Интересно, что в современных балтийских языках (литовский) аблатив сохранился до сих пор.</p>
                <div class="accent-text">
                    📜 Локатив, хоть и слился с предложным падежом в теории, сохранил отдельные формы: “на дому́”, “в снегу́”, “в саду́”. Школьники часто считают это исключениями, но на самом деле это архаические остатки.
                </div>
                <p>Также стоит упомянуть особый падеж — <strong>партитив</strong> (количественный): «купить сахару», «выпить чаю». В современной парадигме эти формы считаются вариантами родительного падежа, но исторически это была отдельная категория. Постепенно партитив вытесняется формами на -а/-я: «сахара», «чая».</p>
            </div>

            <!-- Глава 7. Значение истории падежей для языкознания -->
            <div id="znachenie" class="chapter">
                <h2>Значение истории падежей для изучения языков</h2>
                <p>Изучение эволюции падежей помогает понять не только грамматические закономерности, но и особенности менталитета носителей языка. Переход от синтетического строя (богатая флексия) к аналитическим элементам (предлоги, фиксированный порядок слов) — глобальная тенденция индоевропейских языков. Русский язык остаётся синтетическим, но история падежей показывает, что даже столь устойчивая система постепенно изменяется: исчезают одни падежи, рождаются новые формы.</p>
                <p>Данный проект помогает ученикам глубже осознать природу грамматических категорий и избавиться от стереотипа, что русские падежи «нелогичны». Напротив, многие «исключения» (разносклоняемые существительные, особенности склонения на -мя и путь, сын и т.д.) — это исторические артефакты древних типов склонения.</p>
            </div>

            <!-- Заключение + список источников -->
            <div id="zakl" class="chapter">
                <h2>Заключение</h2>
                <p>В результате исследования мы выяснили, что современная система из шести падежей — итог многовековой эволюции, в ходе которой были утрачены звательный, аблатив и формальный локатив. Тем не менее историческая память языка сохранилась в виде осколков старых падежных форм, которые лингвисты называют «вторым местным», «новым звательным» и партитивом. Понимание истории падежей позволяет лучше усваивать орфографию и склонение, а также воспитывает уважение к богатству родного языка.</p>
                <p>Работа предназначена для демонстрации на уроке русского языка, а также может быть полезна при подготовке к олимпиадам по лингвистике.</p>

                <div style="margin-top: 2rem;">
                    <h3>📚 Список использованной литературы</h3>
                    <ul style="padding-left: 1.3rem; margin-top: 0.5rem; color: #4f3e30;">
                        <li>Зализняк А.А. «Древнерусское ударение» — М., 2014.</li>
                        <li>Иванов В.В. «Историческая грамматика русского языка» — М.: Просвещение, 1990.</li>
                        <li>Ломоносов М.В. «Российская грамматика» (1755, современное переиздание).</li>
                        <li>Мейе А. «Общеславянский язык» — М.: Прогресс, 2000.</li>
                        <li>Плунгян В.А. «Почему языки такие разные» — М.: АСТ-Пресс, 2010.</li>
                        <li>Шахматов А.А. «Историческая морфология русского языка» — М., 1957.</li>
                    </ul>
                </div>
            </div>

            <footer>
                Индивидуальный итоговый проект по русскому языку — История падежей<br>
                Туракулов Азизбек, 9 Д класс, МБОУ СОШ №194, 2026 г.<br>
                Руководитель: Балуева И.М. | Все права на материалы учебно-исследовательские.
            </footer>
        </div>
    </div>

    <!-- Кнопка "Наверх" для удобства -->
    <button class="btn-up" id="scrollToTopBtn">↑ Наверх</button>

    <script>
        const btn = document.getElementById('scrollToTopBtn');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 400) {
                btn.style.display = 'block';
            } else {
                btn.style.display = 'block'; // всегда показываем для удобства
            }
        });
        btn.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });
        // Плавная прокрутка для якорных ссылок
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href').substring(1);
                const targetElement = document.getElementById(targetId);
                if (targetElement) {
                    targetElement.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html>
