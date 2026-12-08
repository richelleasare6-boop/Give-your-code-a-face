# Give-your-code-a-face
Name: Richelle Asare
Cohort: A 
Program: Grade Checker
Project Overview: 
**Live App:** https://score-spark-pass-checker.lovable.app
Description: This project is a Grade Checker that allows users to enter the names and scores of three courses. It calculates the letter grades, individual pass/fail results, average score and overall result.

How to Run the Python Program

1. Open main.py in Google Colab or another Python editor.
2. Run the program.
3. Enter the names and scores of three courses when prompted.
4. The program will display the grades, individual results and overall average.

Testing and Output Comparison

The Python program and Lovable website were tested using the same five test cases to check whether they produced matching results.

Test	Input scores	Python output	Lovable output	Match?
1. Normal test	85, 65, 42	A/PASS, C/PASS, F/FAIL. Average: 64. Overall: PASS	A/PASS, C/PASS, F/FAIL. Average: 64. Overall: PASS	Yes
2. Grade boundaries	80, 70, 60	A/PASS, B/PASS, C/PASS. Average: 70. Overall: PASS	A/PASS, B/PASS, C/PASS. Average: 70. Overall: PASS	Yes
3. Pass/fail boundary	50, 49, 100	D/PASS, F/FAIL, A/PASS. Average: 66.33. Overall: PASS	D/PASS, F/FAIL, A/PASS. Average: 66.33. Overall: PASS	Yes
4. Lowest and highest scores	0, 100, 75	F/FAIL, A/PASS, B/PASS. Average: 58.33. Overall: PASS	F/FAIL, A/PASS, B/PASS. Average: 58.33. Overall: PASS	Yes
5. Invalid input	105, then 85, 65, 42	Rejected 105 and requested a valid score. Final average: 64. Overall: PASS	Rejected 105 and requested a valid score. Final average: 64. Overall: PASS	Yes

All five tests produced matching results in Python and Lovable.

Reflection

I could still recognise my Python program’s grade conditions, pass/fail decisions, score validation and average calculation in the app. The app displayed the same results as Python in all five tests, including the invalid-score test. I checked this by entering the same scores in both. Lovable added the grade thresholds to the website, which I had not specifically requested. This was useful because users can see how grades are awarded. Students could use the app to check their results. Before sharing it, I would improve the instructions, test it with more users and make sure it works on different devices.
