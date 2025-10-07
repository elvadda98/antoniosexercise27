<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Everyday English Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Everyday English Terms</h1>
            <p>Test your knowledge of these common English terms!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>unfortunately</h3>
                    <p><strong>Definition:</strong> Used to express regret or disappointment about a situation.</p>
                    <p><strong>Usage:</strong> Often introduces bad news or disappointing information.</p>
                    <p class="example"><strong>Example:</strong> "Unfortunately, the concert has been canceled due to bad weather."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>run away</h3>
                    <p><strong>Definition:</strong> To leave a place or situation quickly and secretly, especially to escape.</p>
                    <p><strong>Usage:</strong> Can refer to physically escaping or avoiding responsibilities.</p>
                    <p class="example"><strong>Example:</strong> "The dog managed to run away from its owner in the park."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>more or less</h3>
                    <p><strong>Definition:</strong> Approximately; roughly; almost but not completely.</p>
                    <p><strong>Usage:</strong> Used when something is not exact but close enough.</p>
                    <p class="example"><strong>Example:</strong> "The project will cost $5,000, more or less."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>went</h3>
                    <p><strong>Definition:</strong> Past tense of "go"; moved or traveled to a place.</p>
                    <p><strong>Usage:</strong> Describes completed movement or travel in the past.</p>
                    <p class="example"><strong>Example:</strong> "She went to the store to buy some groceries."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>every</h3>
                    <p><strong>Definition:</strong> Used to refer to all members of a group without exception.</p>
                    <p><strong>Usage:</strong> Often used with singular nouns to mean each individual one.</p>
                    <p class="example"><strong>Example:</strong> "Every student in the class passed the exam."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>chair</h3>
                    <p><strong>Definition:</strong> A separate seat for one person, typically with a back and four legs.</p>
                    <p><strong>Usage:</strong> Common furniture item found in homes, offices, and public spaces.</p>
                    <p class="example"><strong>Example:</strong> "Please pull up a chair and join us at the table."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>everyone</h3>
                    <p><strong>Definition:</strong> Every person; all people.</p>
                    <p><strong>Usage:</strong> Refers to all people in a group or all people in general.</p>
                    <p class="example"><strong>Example:</strong> "Everyone enjoyed the party last night."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>low</h3>
                    <p><strong>Definition:</strong> Of less than average height from top to bottom; small in amount or degree.</p>
                    <p><strong>Usage:</strong> Can describe physical height, volume, prices, or quality.</p>
                    <p class="example"><strong>Example:</strong> "The table is too low for comfortable eating."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>tide</h3>
                    <p><strong>Definition:</strong> The regular rise and fall of the sea level caused by gravitational forces.</p>
                    <p><strong>Usage:</strong> Also used metaphorically to describe trends or movements.</p>
                    <p class="example"><strong>Example:</strong> "We walked along the beach when the tide was out."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>ask</h3>
                    <p><strong>Definition:</strong> To say something in order to obtain an answer or information.</p>
                    <p><strong>Usage:</strong> Used when requesting information, permission, or favors.</p>
                    <p class="example"><strong>Example:</strong> "Don't hesitate to ask if you need any help."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">unfortunately</span>
                    <span class="word-option">run away</span>
                    <span class="word-option">more or less</span>
                    <span class="word-option">went</span>
                    <span class="word-option">every</span>
                    <span class="word-option">chair</span>
                    <span class="word-option">everyone</span>
                    <span class="word-option">low</span>
                    <span class="word-option">tide</span>
                    <span class="word-option">ask</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="unfortunately" onclick="selectMatch(this)">unfortunately</div>
                    <div class="match-item" data-word="run away" onclick="selectMatch(this)">run away</div>
                    <div class="match-item" data-word="more or less" onclick="selectMatch(this)">more or less</div>
                    <div class="match-item" data-word="went" onclick="selectMatch(this)">went</div>
                    <div class="match-item" data-word="every" onclick="selectMatch(this)">every</div>
                    <div class="match-item" data-word="chair" onclick="selectMatch(this)">chair</div>
                    <div class="match-item" data-word="everyone" onclick="selectMatch(this)">everyone</div>
                    <div class="match-item" data-word="low" onclick="selectMatch(this)">low</div>
                    <div class="match-item" data-word="tide" onclick="selectMatch(this)">tide</div>
                    <div class="match-item" data-word="ask" onclick="selectMatch(this)">ask</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: "Unfortunately" is used to express:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Happiness</div>
                    <div class="option" onclick="selectOption(this, true)">Regret or disappointment</div>
                    <div class="option" onclick="selectOption(this, false)">Certainty</div>
                    <div class="option" onclick="selectOption(this, false)">Surprise</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: To "run away" means to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Stay in one place</div>
                    <div class="option" onclick="selectOption(this, true)">Leave quickly to escape</div>
                    <div class="option" onclick="selectOption(this, false)">Walk slowly</div>
                    <div class="option" onclick="selectOption(this, false)">Arrive somewhere</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: "More or less" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Exactly</div>
                    <div class="option" onclick="selectOption(this, true)">Approximately</div>
                    <div class="option" onclick="selectOption(this, false)">Completely different</div>
                    <div class="option" onclick="selectOption(this, false)">Much more</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: "Went" is the past tense of:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Come</div>
                    <div class="option" onclick="selectOption(this, true)">Go</div>
                    <div class="option" onclick="selectOption(this, false)">See</div>
                    <div class="option" onclick="selectOption(this, false)">Do</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: "Every" refers to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Only some members</div>
                    <div class="option" onclick="selectOption(this, true)">All members without exception</div>
                    <div class="option" onclick="selectOption(this, false)">No members</div>
                    <div class="option" onclick="selectOption(this, false)">Most members</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: A "chair" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A type of food</div>
                    <div class="option" onclick="selectOption(this, true)">A piece of furniture for sitting</div>
                    <div class="option" onclick="selectOption(this, false)">A vehicle</div>
                    <div class="option" onclick="selectOption(this, false)">A building</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 7: "Everyone" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Only one person</div>
                    <div class="option" onclick="selectOption(this, true)">Every person</div>
                    <div class="option" onclick="selectOption(this, false)">No one</div>
                    <div class="option" onclick="selectOption(this, false)">Some people</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 8: Something that is "low" has:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Great height</div>
                    <div class="option" onclick="selectOption(this, true)">Small height or amount</div>
                    <div class="option" onclick="selectOption(this, false)">No height</div>
                    <div class="option" onclick="selectOption(this, false)">Medium height</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 9: "Tide" refers to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Wind patterns</div>
                    <div class="option" onclick="selectOption(this, true)">The rise and fall of sea levels</div>
                    <div class="option" onclick="selectOption(this, false)">Mountain heights</div>
                    <div class="option" onclick="selectOption(this, false)">Cloud formations</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 10: To "ask" means to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Give information</div>
                    <div class="option" onclick="selectOption(this, true)">Request information or help</div>
                    <div class="option" onclick="selectOption(this, false)">Ignore someone</div>
                    <div class="option" onclick="selectOption(this, false)">Answer a question</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "unfortunately", text: "Used to express regret or disappointment" },
            { meaning: "run away", text: "To leave quickly to escape" },
            { meaning: "more or less", text: "Approximately; roughly" },
            { meaning: "went", text: "Past tense of go; moved or traveled" },
            { meaning: "every", text: "All members without exception" },
            { meaning: "chair", text: "A piece of furniture for sitting" },
            { meaning: "everyone", text: "Every person; all people" },
            { meaning: "low", text: "Small in height or amount" },
            { meaning: "tide", text: "The rise and fall of sea levels" },
            { meaning: "ask", text: "To request information or help" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "<input type='text' class='fill-blank' data-answer='Unfortunately' placeholder='answer'>, the concert has been canceled due to bad weather.", answer: "Unfortunately" },
            { text: "The dog managed to <input type='text' class='fill-blank' data-answer='run away' placeholder='answer'> from its owner in the park.", answer: "run away" },
            { text: "The project will cost $5,000, <input type='text' class='fill-blank' data-answer='more or less' placeholder='answer'>.", answer: "more or less" },
            { text: "She <input type='text' class='fill-blank' data-answer='went' placeholder='answer'> to the store to buy some groceries.", answer: "went" },
            { text: "<input type='text' class='fill-blank' data-answer='Every' placeholder='answer'> student in the class passed the exam.", answer: "Every" },
            { text: "Please pull up a <input type='text' class='fill-blank' data-answer='chair' placeholder='answer'> and join us at the table.", answer: "chair" },
            { text: "<input type='text' class='fill-blank' data-answer='Everyone' placeholder='answer'> enjoyed the party last night.", answer: "Everyone" },
            { text: "The table is too <input type='text' class='fill-blank' data-answer='low' placeholder='answer'> for comfortable eating.", answer: "low" },
            { text: "We walked along the beach when the <input type='text' class='fill-blank' data-answer='tide' placeholder='answer'> was out.", answer: "tide" },
            { text: "Don't hesitate to <input type='text' class='fill-blank' data-answer='ask' placeholder='answer'> if you need any help.", answer: "ask" },
            { text: "<input type='text' class='fill-blank' data-answer='Unfortunately' placeholder='answer'>, we arrived too late to see the beginning of the movie.", answer: "Unfortunately" },
            { text: "Children sometimes <input type='text' class='fill-blank' data-answer='run away' placeholder='answer'> from home when they're upset.", answer: "run away" },
            { text: "The meeting will last an hour, <input type='text' class='fill-blank' data-answer='more or less' placeholder='answer'>.", answer: "more or less" },
            { text: "He <input type='text' class='fill-blank' data-answer='went' placeholder='answer'> to university in another city.", answer: "went" },
            { text: "<input type='text' class='fill-blank' data-answer='Every' placeholder='answer'> time I visit, I discover something new.", answer: "Every" },
            { text: "The office <input type='text' class='fill-blank' data-answer='chair' placeholder='answer'> was adjustable for comfort.", answer: "chair" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
