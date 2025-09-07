<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Introduction to Rational Numbers, Integers & Absolute Value</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/lucide/0.263.1/umd/lucide.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: #f9fafb;
            min-height: 100vh;
            padding: 1.5rem;
        }
        
        .container {
            max-width: 64rem;
            margin: 0 auto;
        }
        
        .lesson-card {
            background: white;
            border-radius: 0.5rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
            padding: 1.5rem;
        }
        
        .title {
            font-size: 1.875rem;
            font-weight: bold;
            text-align: center;
            color: #1e40af;
            margin-bottom: 1.5rem;
        }
        
        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
        }
        
        .nav-btn {
            padding: 0.5rem 0.75rem;
            border-radius: 0.25rem;
            border: none;
            cursor: pointer;
            font-size: 0.875rem;
            transition: all 0.2s;
        }
        
        .nav-btn.active {
            background-color: #3b82f6;
            color: white;
        }
        
        .nav-btn:not(.active) {
            background-color: #e5e7eb;
            color: #374151;
        }
        
        .nav-btn:hover:not(.active) {
            background-color: #d1d5db;
        }
        
        .progress-bar {
            width: 100%;
            height: 0.5rem;
            background-color: #e5e7eb;
            border-radius: 9999px;
            margin-bottom: 1.5rem;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background-color: #3b82f6;
            transition: width 0.3s;
        }
        
        .section {
            display: none;
        }
        
        .section.active {
            display: block;
        }
        
        .section-title {
            font-size: 1.5rem;
            font-weight: bold;
            color: #2563eb;
            margin-bottom: 1.5rem;
        }
        
        .highlight-box {
            padding: 1rem;
            border-radius: 0.5rem;
            margin-bottom: 1.5rem;
        }
        
        .yellow-box {
            background-color: #fefce8;
            border-left: 4px solid #facc15;
        }
        
        .blue-box {
            background-color: #eff6ff;
        }
        
        .green-box {
            background-color: #f0fdf4;
        }
        
        .purple-box {
            background-color: #faf5ff;
        }
        
        .orange-box {
            background-color: #fff7ed;
        }
        
        .grid {
            display: grid;
            gap: 1rem;
        }
        
        .grid-2 {
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        }
        
        .grid-3 {
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            text-align: center;
        }
        
        .border-card {
            background: white;
            border: 1px solid #e5e7eb;
            border-radius: 0.5rem;
            padding: 1rem;
        }
        
        .vocab-term {
            margin-bottom: 0.5rem;
        }
        
        .vocab-term strong {
            color: #2563eb;
        }
        
        .number-line-container {
            text-align: center;
            margin: 1rem 0;
        }
        
        .practice-input {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 0.75rem;
            flex-wrap: wrap;
        }
        
        .practice-input input {
            border: 1px solid #d1d5db;
            border-radius: 0.25rem;
            padding: 0.25rem 0.5rem;
            width: 4rem;
        }
        
        .btn {
            padding: 0.25rem 0.75rem;
            border-radius: 0.25rem;
            border: none;
            cursor: pointer;
            font-size: 0.875rem;
            transition: all 0.2s;
        }
        
        .btn-blue {
            background-color: #3b82f6;
            color: white;
        }
        
        .btn-blue:hover {
            background-color: #2563eb;
        }
        
        .btn-gray {
            background-color: #6b7280;
            color: white;
        }
        
        .btn-gray:hover {
            background-color: #4b5563;
        }
        
        .btn:disabled {
            background-color: #d1d5db;
            cursor: not-allowed;
        }
        
        .quiz-question {
            background: white;
            border: 1px solid #e5e7eb;
            border-radius: 0.5rem;
            padding: 1rem;
            margin-bottom: 1.5rem;
        }
        
        .quiz-options {
            display: grid;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }
        
        .quiz-option {
            text-align: left;
            padding: 0.75rem;
            border: 1px solid #d1d5db;
            border-radius: 0.25rem;
            background-color: #f9fafb;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .quiz-option:hover {
            background-color: #f3f4f6;
        }
        
        .quiz-option.selected {
            background-color: #dbeafe;
            border-color: #93c5fd;
        }
        
        .quiz-option.correct {
            background-color: #dcfce7;
            border-color: #86efac;
        }
        
        .quiz-option.incorrect {
            background-color: #fee2e2;
            border-color: #fca5a5;
        }
        
        .explanation {
            margin-top: 1rem;
            padding: 0.75rem;
            background-color: #eff6ff;
            border-radius: 0.25rem;
        }
        
        .feedback {
            font-size: 0.875rem;
            font-weight: 600;
            margin-left: 0.5rem;
        }
        
        .feedback.correct {
            color: #16a34a;
        }
        
        .feedback.incorrect {
            color: #dc2626;
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 1.5rem;
        }
        
        .nav-button {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.5rem 1rem;
            border-radius: 0.25rem;
            border: none;
            cursor: pointer;
            transition: all 0.2s;
            font-size: 0.875rem;
        }
        
        .nav-button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        
        .nav-button:not(:disabled):hover {
            opacity: 0.8;
        }
        
        .vocab-reference {
            margin-top: 2rem;
            background-color: #f9fafb;
            padding: 1rem;
            border-radius: 0.5rem;
        }
        
        .quick-check {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin: 0.5rem 0;
        }
        
        .quick-check button {
            padding: 0.25rem 0.75rem;
            border: 1px solid #d1d5db;
            border-radius: 0.25rem;
            background: white;
            cursor: pointer;
            font-size: 0.875rem;
        }
        
        .quick-check button:hover {
            background-color: #eff6ff;
        }
        
        .text-center { text-align: center; }
        .text-sm { font-size: 0.875rem; }
        .text-xs { font-size: 0.75rem; }
        .font-semibold { font-weight: 600; }
        .font-bold { font-weight: 700; }
        .mb-2 { margin-bottom: 0.5rem; }
        .mb-3 { margin-bottom: 0.75rem; }
        .mb-4 { margin-bottom: 1rem; }
        .mt-2 { margin-top: 0.5rem; }
        .mt-4 { margin-top: 1rem; }
        .space-y-1 > * + * { margin-top: 0.25rem; }
        .space-y-2 > * + * { margin-top: 0.5rem; }
        .space-y-3 > * + * { margin-top: 0.75rem; }
        .bg-white { background: white; }
        .text-gray-600 { color: #4b5563; }
        .text-gray-700 { color: #374151; }
        .text-blue-600 { color: #2563eb; }
        .text-green-600 { color: #16a34a; }
        .text-red-600 { color: #dc2626; }
    </style>
</head>
<body>
    <div class="container">
        <div class="lesson-card">
            <h1 class="title">Introduction to Rational Numbers, Integers & Absolute Value</h1>
            
            <!-- Navigation -->
            <div class="nav-buttons">
                <button class="nav-btn active" onclick="showSection(0)">Introduction</button>
                <button class="nav-btn" onclick="showSection(1)">Integers</button>
                <button class="nav-btn" onclick="showSection(2)">Rational Numbers</button>
                <button class="nav-btn" onclick="showSection(3)">Absolute Value</button>
                <button class="nav-btn" onclick="showSection(4)">Practice Quiz</button>
            </div>
            
            <!-- Progress Bar -->
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill" style="width: 20%;"></div>
            </div>
            
            <!-- Section 0: Introduction -->
            <div class="section active" id="section0">
                <h2 class="section-title">Welcome to Rational Numbers!</h2>
                
                <div class="highlight-box yellow-box">
                    <h3 class="font-semibold mb-2">What You'll Learn Today:</h3>
                    <ul style="list-style-type: disc; padding-left: 1.25rem;">
                        <li>What integers are and how they relate to whole numbers</li>
                        <li>Understanding rational numbers and how to identify them</li>
                        <li>Absolute value and its real-world meaning</li>
                        <li>How these numbers appear on the number line</li>
                    </ul>
                </div>
                
                <div class="grid grid-2">
                    <div class="highlight-box blue-box">
                        <h4 class="font-semibold mb-2">📚 Vocabulary Preview</h4>
                        <div class="vocab-term">
                            <strong>Integer:</strong> Whole numbers and their opposites: ..., -3, -2, -1, 0, 1, 2, 3, ...
                        </div>
                        <div class="vocab-term">
                            <strong>Rational Number:</strong> Any number that can be expressed as a fraction a/b where a and b are integers and b ≠ 0
                        </div>
                        <div class="vocab-term">
                            <strong>Absolute Value:</strong> The distance of a number from zero on the number line, always positive
                        </div>
                    </div>
                    
                    <div class="highlight-box green-box">
                        <h4 class="font-semibold mb-2">🎯 Learning Goals</h4>
                        <div class="text-sm space-y-1">
                            <div>✓ Identify different types of numbers</div>
                            <div>✓ Plot numbers on a number line</div>
                            <div>✓ Calculate absolute values</div>
                            <div>✓ Solve real-world problems</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Section 1: Integers -->
            <div class="section" id="section1">
                <h2 class="section-title">Integers</h2>
                
                <div class="highlight-box blue-box">
                    <p class="mb-4"><strong>Integers</strong> are whole numbers and their opposites: ..., -3, -2, -1, 0, 1, 2, 3, ...</p>
                    
                    <div class="grid grid-3">
                        <div style="background-color: #fee2e2; padding: 0.75rem; border-radius: 0.25rem;">
                            <h4 class="font-semibold text-red-600">Negative Integers</h4>
                            <p>..., -3, -2, -1</p>
                        </div>
                        <div style="background-color: #f3f4f6; padding: 0.75rem; border-radius: 0.25rem;">
                            <h4 class="font-semibold">Zero</h4>
                            <p>0</p>
                        </div>
                        <div style="background-color: #dcfce7; padding: 0.75rem; border-radius: 0.25rem;">
                            <h4 class="font-semibold text-green-600">Positive Integers</h4>
                            <p>1, 2, 3, ...</p>
                        </div>
                    </div>
                </div>
                
                <div class="border-card">
                    <h3 class="font-semibold mb-3">Integer Number Line</h3>
                    <div class="number-line-container">
                        <svg width="600" height="80" style="border: 1px solid #e5e7eb; border-radius: 0.25rem;">
                            <line x1="50" y1="40" x2="550" y2="40" stroke="black" stroke-width="2"/>
                            <!-- Tick marks -->
                            <g id="integerTicks"></g>
                            <!-- Zero marker -->
                            <line x1="300" y1="30" x2="300" y2="50" stroke="red" stroke-width="3"/>
                            <text x="300" y="25" text-anchor="middle" font-size="14" fill="red" font-weight="bold">0</text>
                            <!-- Example points -->
                            <circle cx="175" cy="40" r="5" fill="blue"/> <!-- -5 -->
                            <circle cx="225" cy="40" r="5" fill="blue"/> <!-- -3 -->
                            <circle cx="300" cy="40" r="5" fill="blue"/> <!-- 0 -->
                            <circle cx="375" cy="40" r="5" fill="blue"/> <!-- 3 -->
                            <circle cx="475" cy="40" r="5" fill="blue"/> <!-- 7 -->
                        </svg>
                        <p class="text-center mt-2 text-sm text-gray-600">Blue dots show examples of integers on the number line</p>
                    </div>
                </div>
                
                <div class="highlight-box orange-box">
                    <h3 class="font-semibold mb-2">🌡️ Real-World Example</h3>
                    <p>Temperature can be described using integers:</p>
                    <ul style="list-style-type: disc; padding-left: 1.25rem;" class="mt-2 space-y-1">
                        <li><strong>-5°F:</strong> 5 degrees below freezing (negative integer)</li>
                        <li><strong>0°F:</strong> Exactly at freezing point (zero)</li>
                        <li><strong>75°F:</strong> A warm day (positive integer)</li>
                    </ul>
                </div>
                
                <div class="highlight-box purple-box">
                    <h3 class="font-semibold mb-2">🤔 Think About It</h3>
                    <p><strong>Question:</strong> Is -2.5 an integer?</p>
                    <details class="bg-white p-2 border-radius: 0.25rem; margin-top: 0.5rem;">
                        <summary style="cursor: pointer; font-weight: 600;">Click for answer</summary>
                        <p class="mt-2">No! -2.5 is not an integer because it's not a whole number. Integers don't have decimal parts.</p>
                    </details>
                </div>
            </div>
            
            <!-- Section 2: Rational Numbers -->
            <div class="section" id="section2">
                <h2 class="section-title">Rational Numbers</h2>
                
                <div class="highlight-box green-box">
                    <p class="mb-4">A <strong>rational number</strong> is any number that can be written as a fraction a/b where:</p>
                    <ul style="list-style-type: disc; padding-left: 1.25rem;">
                        <li>a and b are integers</li>
                        <li>b ≠ 0 (we can't divide by zero!)</li>
                    </ul>
                </div>
                
                <div class="grid grid-2">
                    <div class="border-card">
                        <h3 class="font-semibold text-green-600 mb-2">✅ Rational Numbers</h3>
                        <div class="space-y-2 text-sm">
                            <div><strong>1/2</strong> = 0.5 (fraction)</div>
                            <div><strong>3</strong> = 3/1 (whole number)</div>
                            <div><strong>-7</strong> = -7/1 (negative integer)</div>
                            <div><strong>0.25</strong> = 1/4 (terminating decimal)</div>
                            <div><strong>0.333...</strong> = 1/3 (repeating decimal)</div>
                        </div>
                    </div>
                    
                    <div class="border-card">
                        <h3 class="font-semibold text-red-600 mb-2">❌ Irrational Numbers</h3>
                        <div class="space-y-2 text-sm">
                            <div><strong>√2</strong> ≈ 1.414... (non-repeating)</div>
                            <div><strong>π</strong> ≈ 3.14159... (non-repeating)</div>
                            <div><strong>√3</strong> ≈ 1.732... (non-repeating)</div>
                            <div class="text-gray-600 text-xs mt-2">These cannot be written as simple fractions</div>
                        </div>
                    </div>
                </div>
                
                <div class="highlight-box yellow-box">
                    <h3 class="font-semibold mb-2">🧮 Practice Converting</h3>
                    <div class="grid grid-2">
                        <div>
                            <p><strong>Convert to fraction:</strong></p>
                            <div class="mt-2 space-y-1">
                                <div>0.5 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">1/2</span></div>
                                <div>0.75 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">3/4</span></div>
                                <div>-2 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">-2/1</span></div>
                            </div>
                        </div>
                        <div>
                            <p><strong>Convert to decimal:</strong></p>
                            <div class="mt-2 space-y-1">
                                <div>1/4 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">0.25</span></div>
                                <div>3/8 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">0.375</span></div>
                                <div>2/3 = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">0.666...</span></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Section 3: Absolute Value -->
            <div class="section" id="section3">
                <h2 class="section-title">Absolute Value</h2>
                
                <div class="highlight-box purple-box">
                    <p class="mb-4">The <strong>absolute value</strong> of a number is its distance from zero on the number line.</p>
                    <div class="text-center" style="font-size: 1.25rem; font-weight: bold; color: #7c3aed;">|a| = distance from a to 0</div>
                    <p class="text-center mt-2 text-sm text-gray-600">Absolute value is ALWAYS positive (or zero)</p>
                </div>
                
                <div class="border-card">
                    <h3 class="font-semibold mb-3">Visual Example</h3>
                    <div class="number-line-container">
                        <svg width="600" height="80" style="border: 1px solid #e5e7eb; border-radius: 0.25rem;">
                            <line x1="50" y1="40" x2="550" y2="40" stroke="black" stroke-width="2"/>
                            <!-- Tick marks for -6 to 6 -->
                            <g id="absoluteTicks"></g>
                            <!-- Zero marker -->
                            <line x1="300" y1="30" x2="300" y2="50" stroke="red" stroke-width="3"/>
                            <text x="300" y="25" text-anchor="middle" font-size="14" fill="red" font-weight="bold">0</text>
                            <!-- -4 and 4 points -->
                            <circle cx="200" cy="40" r="5" fill="blue"/> <!-- -4 -->
                            <circle cx="400" cy="40" r="5" fill="blue"/> <!-- 4 -->
                        </svg>
                        <div class="text-center mt-4 space-y-2">
                            <p>Both -4 and 4 are exactly 4 units from zero</p>
                            <p style="font-size: 1.125rem;"><strong>|-4| = 4</strong> and <strong>|4| = 4</strong></p>
                        </div>
                    </div>
                </div>
                
                <div class="grid grid-2">
                    <div class="highlight-box blue-box">
                        <h3 class="font-semibold mb-2">Examples</h3>
                        <div class="space-y-2">
                            <div>|7| = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">7</span></div>
                            <div>|-3| = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">3</span></div>
                            <div>|0| = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">0</span></div>
                            <div>|-1.5| = <span class="bg-white" style="padding: 0.25rem 0.5rem; border-radius: 0.25rem;">1.5</span></div>
                        </div>
                    </div>
                    
                    <div class="highlight-box orange-box">
                        <h3 class="font-semibold mb-2">🌍 Real-World Uses</h3>
                        <div class="space-y-1 text-sm">
                            <div><strong>Temperature:</strong> "It's 10° below zero" = |-10°| = 10°</div>
                            <div><strong>Elevation:</strong> "200 feet below sea level" = |-200| = 200</div>
                            <div><strong>Money:</strong> "Debt of $50" = |-50| = $50</div>
                            <div><strong>Distance:</strong> How far you are from home</div>
                        </div>
                    </div>
                </div>
                
                <div class="highlight-box green-box">
                    <h3 class="font-semibold mb-2">🎯 Interactive Practice</h3>
                    <div class="space-y-3">
                        <div class="practice-input">
                            <span>|−8| = </span>
                            <input type="number" id="practice0" placeholder="?">
                            <button class="btn btn-blue" onclick="checkPractice(0, 8)">Check</button>
                            <span id="feedback0" class="feedback"></span>
                        </div>
                        <div class="practice-input">
                            <span>|15| = </span>
                            <input type="number" id="practice1" placeholder="?">
                            <button class="btn btn-blue" onclick="checkPractice(1, 15)">Check</button>
                            <span id="feedback1" class="feedback"></span>
                        </div>
                        <div class="practice-input">
                            <span>|−2.5| = </span>
                            <input type="number" step="0.1" id="practice2" placeholder="?">
                            <button class="btn btn-blue" onclick="checkPractice(2, 2.5)">Check</button>
                            <span id="feedback2" class="feedback"></span>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Section 4: Practice Quiz -->
            <div class="section" id="section4">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.5rem;">
                    <h2 class="section-title">Practice Quiz</h2>
                    <button class="btn btn-gray" onclick="resetQuiz()" style="display: flex; align-items: center; gap: 0.5rem;">
                        <span>🔄</span> Reset
                    </button>
                </div>
                
                <div class="quiz-question">
                    <h3 class="font-semibold mb-3">Question 1</h3>
                    <p class="mb-4">Which of the following is NOT a rational number?</p>
                    <div class="quiz-options" id="quiz0">
                        <button class="quiz-option" onclick="selectAnswer(0, 0)">A. 1/2</button>
                        <button class="quiz-option" onclick="selectAnswer(0, 1)">B. 0.75</button>
                        <button class="quiz-option" onclick="selectAnswer(0, 2)">C. √2</button>
                        <button class="quiz-option" onclick="selectAnswer(0, 3)">D. -3</button>
                    </div>
                    <button class="btn btn-blue" id="checkBtn0" onclick="checkQuizAnswer(0, 2)" disabled>Check Answer</button>
                    <span id="quizResult0" class="feedback"></span>
                    <div id="explanation0" class="explanation" style="display: none;">
                        <strong>Explanation:</strong> √2 is irrational because it cannot be expressed as a simple fraction.
                    </div>
                </div>
                
                <div class="quiz-question">
                    <h3 class="font-semibold mb-3">Question 2</h3>
                    <p class="mb-4">What is the absolute value of -7?</p>
                    <div class="quiz-options" id="quiz1">
                        <button class="quiz-option" onclick="selectAnswer(1, 0)">A. 7</button>
                        <button class="quiz-option" onclick="selectAnswer(1, 1)">B. -7</button>
                        <button class="quiz-option" onclick="selectAnswer(1, 2)">C. 0</button>
                        <button class="quiz-option" onclick="selectAnswer(1, 3)">D. 14</button>
                    </div>
                    <button class="btn btn-blue" id="checkBtn1" onclick="checkQuizAnswer(1, 0)" disabled>Check Answer</button>
                    <span id="quizResult1" class="feedback"></span>
                    <div id="explanation1" class="explanation" style="display: none;">
                        <strong>Explanation:</strong> Absolute value is always positive, so |-7| = 7.
                    </div>
                </div>
                
                <div class="quiz-question">
                    <h3 class="font-semibold mb-3">Question 3</h3>
                    <p class="mb-4">Which set contains all integers from -3 to 2?</p>
                    <div class="quiz-options" id="quiz2">
                        <button class="quiz-option" onclick="selectAnswer(2, 0)">A. {-3, -2, -1, 0, 1, 2}</button>
                        <button class="quiz-option" onclick="selectAnswer(2, 1)">B. {-3, -2, -1, 1, 2}</button>
                        <button class="quiz-option" onclick="selectAnswer(2, 2)">C. {-2, -1, 0, 1, 2}</button>
                        <button class="quiz-option" onclick="selectAnswer(2, 3)">D. {-3, -1, 0, 1}</button>
                    </div>
                    <button class="btn btn-blue" id="checkBtn2" onclick="checkQuizAnswer(2, 0)" disabled>Check Answer</button>
                    <span id="quizResult2" class="feedback"></span>
                    <div id="explanation2" class="explanation" style="display: none;">
                        <strong>Explanation:</strong> Integers from -3 to 2 include all whole numbers in that range.
                    </div>
                </div>
                
                <div class="highlight-box" style="background-color: #f9fafb;">
                    <h3 class="font-semibold mb-2">📊 Quick Check</h3>
                    <p class="text-sm text-gray-600 mb-2">Circle all the rational numbers:</p>
                    <div class="quick-check">
                        <button onclick="toggleRational(this)">1/2</button>
                        <button onclick="toggleRational(this)">√7</button>
                        <button onclick="toggleRational(this)">-3</button>
                        <button onclick="toggleRational(this)">0.25</button>
                        <button onclick="toggleRational(this)">π</button>
                        <button onclick="toggleRational(this)">0</button>
                        <button onclick="toggleRational(this)">2.333...</button>
                        <button onclick="toggleRational(this)">√16</button>
                    </div>
                    <p class="text-xs text-gray-500 mt-2">
                        Answers: 1/2, -3, 0.25, 0, 2.333..., √16 (=4) are rational
                    </p>
                </div>
            </div>
            
            <!-- Navigation -->
            <div class="navigation">
                <button class="nav-button btn-gray" id="prevBtn" onclick="previousSection()">
                    <span>←</span> Previous
                </button>
                <button class="nav-button btn-blue" id="nextBtn" onclick="nextSection()">
                    Next <span>→</span>
                </button>
            </div>
            
            <!-- Vocabulary Reference -->
            <div class="vocab-reference">
                <h3 class="font-semibold mb-2">📖 Vocabulary Reference</h3>
                <div class="grid grid-2 text-sm">
                    <div>
                        <strong class="text-blue-600">Integer:</strong>
                        <span class="text-gray-700"> Whole numbers and their opposites: ..., -3, -2, -1, 0, 1, 2, 3, ...</span>
                    </div>
                    <div>
                        <strong class="text-blue-600">Rational Number:</strong>
                        <span class="text-gray-700"> Any number that can be expressed as a fraction a/b where a and b are integers and b ≠ 0</span>
                    </div>
                    <div>
                        <strong class="text-blue-600">Absolute Value:</strong>
                        <span class="text-gray-700"> The distance of a number from zero on the number line, always positive</span>
                    </div>
                    <div>
                        <strong class="text-blue-600">Opposite:</strong>
                        <span class="text-gray-700"> Two numbers that are the same distance from zero but on different sides</span>
                    </div>
                    <div>
                        <strong class="text-blue-600">Natural Numbers:</strong>
                        <span class="text-gray-700"> Counting numbers: 1, 2, 3, 4, ...</span>
                    </div>
                    <div>
                        <strong class="text-blue-600">Whole Numbers:</strong>
                        <span class="text-gray-700"> Natural numbers plus zero: 0, 1, 2, 3, ...</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        let currentSection = 0;
        let selectedAnswers = {};
        let quizResults = {};
        let practiceResults = {};
        
        // Initialize number line tick marks
        function initializeNumberLines() {
            // Integer number line (-8 to 8)
            const integerTicks = document.getElementById('integerTicks');
            for (let i = -8; i <= 8; i++) {
                const x = 50 + ((i + 8) / 16) * 500;
                const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
                line.setAttribute('x1', x);
                line.setAttribute('y1', 35);
                line.setAttribute('x2', x);
                line.setAttribute('y2', 45);
                line.setAttribute('stroke', 'black');
                
                const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                text.setAttribute('x', x);
                text.setAttribute('y', 60);
                text.setAttribute('text-anchor', 'middle');
                text.setAttribute('font-size', '12');
                text.textContent = i;
                
                integerTicks.appendChild(line);
                integerTicks.appendChild(text);
            }
            
            // Absolute value number line (-6 to 6)
            const absoluteTicks = document.getElementById('absoluteTicks');
            for (let i = -6; i <= 6; i++) {
                const x = 50 + ((i + 6) / 12) * 500;
                const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
                line.setAttribute('x1', x);
                line.setAttribute('y1', 35);
                line.setAttribute('x2', x);
                line.setAttribute('y2', 45);
                line.setAttribute('stroke', 'black');
                
                const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                text.setAttribute('x', x);
                text.setAttribute('y', 60);
                text.setAttribute('text-anchor', 'middle');
                text.setAttribute('font-size', '12');
                text.textContent = i;
                
                absoluteTicks.appendChild(line);
                absoluteTicks.appendChild(text);
            }
        }
        
        function showSection(sectionIndex) {
            // Hide all sections
            const sections = document.querySelectorAll('.section');
            sections.forEach(section => section.classList.remove('active'));
            
            // Show selected section
            document.getElementById(`section${sectionIndex}`).classList.add('active');
            
            // Update navigation buttons
            const navBtns = document.querySelectorAll('.nav-btn');
            navBtns.forEach((btn, index) => {
                btn.classList.toggle('active', index === sectionIndex);
            });
            
            // Update progress bar
            const progress = ((sectionIndex + 1) / 5) * 100;
            document.getElementById('progressFill').style.width = `${progress}%`;
            
            // Update navigation buttons
            document.getElementById('prevBtn').disabled = sectionIndex === 0;
            document.getElementById('nextBtn').disabled = sectionIndex === 4;
            
            currentSection = sectionIndex;
        }
        
        function previousSection() {
            if (currentSection > 0) {
                showSection(currentSection - 1);
            }
        }
        
        function nextSection() {
            if (currentSection < 4) {
                showSection(currentSection + 1);
            }
        }
        
        function selectAnswer(questionIndex, answerIndex) {
            selectedAnswers[questionIndex] = answerIndex;
            
            // Update visual selection
            const options = document.querySelectorAll(`#quiz${questionIndex} .quiz-option`);
            options.forEach((option, index) => {
                option.classList.toggle('selected', index === answerIndex);
            });
            
            // Enable check button
            document.getElementById(`checkBtn${questionIndex}`).disabled = false;
        }
        
        function checkQuizAnswer(questionIndex, correctAnswer) {
            const userAnswer = selectedAnswers[questionIndex];
            const isCorrect = userAnswer === correctAnswer;
            
            quizResults[questionIndex] = isCorrect;
            
            // Update option styles
            const options = document.querySelectorAll(`#quiz${questionIndex} .quiz-option`);
            options.forEach((option, index) => {
                if (index === correctAnswer) {
                    option.classList.add('correct');
                } else if (index === userAnswer && !isCorrect) {
                    option.classList.add('incorrect');
                }
                option.disabled = true;
            });
            
            // Show result
            const resultSpan = document.getElementById(`quizResult${questionIndex}`);
            if (isCorrect) {
                resultSpan.textContent = 'Correct! ✓';
                resultSpan.className = 'feedback correct';
            } else {
                resultSpan.textContent = 'Incorrect ✗';
                resultSpan.className = 'feedback incorrect';
            }
            
            // Show explanation
            document.getElementById(`explanation${questionIndex}`).style.display = 'block';
            
            // Disable check button
            document.getElementById(`checkBtn${questionIndex}`).disabled = true;
        }
        
        function checkPractice(questionIndex, correctAnswer) {
            const userInput = document.getElementById(`practice${questionIndex}`);
            const userAnswer = parseFloat(userInput.value);
            const isCorrect = Math.abs(userAnswer - correctAnswer) < 0.001;
            
            const feedbackSpan = document.getElementById(`feedback${questionIndex}`);
            if (isCorrect) {
                feedbackSpan.textContent = '✓ Correct!';
                feedbackSpan.className = 'feedback correct';
            } else {
                feedbackSpan.textContent = `✗ Incorrect. Answer: ${correctAnswer}`;
                feedbackSpan.className = 'feedback incorrect';
            }
            
            practiceResults[questionIndex] = { correct: isCorrect, answer: correctAnswer };
        }
        
        function toggleRational(button) {
            button.style.backgroundColor = button.style.backgroundColor === 'rgb(34, 197, 94)' ? 'white' : '#22c55e';
            button.style.color = button.style.backgroundColor === 'rgb(34, 197, 94)' ? 'white' : 'black';
        }
        
        function resetQuiz() {
            selectedAnswers = {};
            quizResults = {};
            practiceResults = {};
            
            // Reset quiz options
            document.querySelectorAll('.quiz-option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
                option.disabled = false;
            });
            
            // Reset check buttons
            document.querySelectorAll('[id^="checkBtn"]').forEach(btn => {
                btn.disabled = true;
            });
            
            // Clear feedback
            document.querySelectorAll('.feedback').forEach(span => {
                span.textContent = '';
                span.className = 'feedback';
            });
            
            // Hide explanations
            document.querySelectorAll('.explanation').forEach(exp => {
                exp.style.display = 'none';
            });
            
            // Clear practice inputs
            document.querySelectorAll('[id^="practice"]').forEach(input => {
                input.value = '';
            });
            
            // Reset rational number buttons
            document.querySelectorAll('.quick-check button').forEach(btn => {
                btn.style.backgroundColor = 'white';
                btn.style.color = 'black';
            });
        }
        
        // Initialize when page loads
        document.addEventListener('DOMContentLoaded', function() {
            initializeNumberLines();
            showSection(0);
        });
    </script>
</body>
</html>
