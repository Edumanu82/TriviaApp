Project 5 – Trivia Challenge

Submitted by: Eduardo M. Sanchez-Pereyra

Trivia Challenge is a dynamic trivia game app that fetches real-time trivia questions from the Open Trivia Database API. Users can customize the number, category, difficulty, and type of questions before starting the quiz. The app presents questions in a List view, allows answer selection, calculates a score, and includes a countdown timer for added challenge.

Time spent: 8–10 hours spent in total

Required Features

The following required functionality is completed:

 App launches to an Options screen where user can modify the types of questions presented when the game starts. Users can choose:

 Number of questions

 Category of questions

 Difficulty of questions

 Type of questions (Multiple Choice or True/False)

 User can tap a button to start trivia game, which presents questions and answers in a List view.

 Selected choices are marked as user taps their choice (answers are highlighted before submission).

 User can submit choices and is presented with a score on the trivia game.

Optional Features

The following optional features are implemented:

 Answers are marked as correct (green) or incorrect (red) after submitting choices.

 A countdown timer (20 seconds per question) is implemented. The quiz automatically submits answers when the timer expires.

Additional Features

 Dynamic REST API integration using Open Trivia Database.

 JSON parsing using Codable.

 Shuffled answer order for each question.

 Progress bar showing remaining quiz time.

 Auto-submit behavior if time runs out.

 Clean and responsive SwiftUI List layout.

 Error handling for API failures.

Video Walkthrough

Here’s a walkthrough of implemented user stories:

https://www.loom.com/share/90f4eec1ca32435f88964bfc068fc5ad

Notes

One of the main challenges encountered was handling HTML-encoded strings returned by the Open Trivia API (e.g., &quot;, &#039;). Using NSAttributedString to decode HTML caused a runtime crash in the iOS 26 simulator due to SwiftUI's AttributeGraph rendering behavior.

This was resolved by implementing a custom HTML entity decoding extension for String, which safely converts encoded characters without using NSAttributedString.

Another challenge was implementing a timer that dynamically adjusts based on the number of questions. The solution involved calculating total time as:

totalSeconds = numberOfQuestions × 20

The app also required careful state management to:

Disable the Submit button until all questions are answered

Lock selections after submission

Automatically submit when the timer reaches zero

License
Copyright 2026 Eduardo M. Sanchez-Pereyra

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
