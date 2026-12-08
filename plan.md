PSEUDOCODE

START
    Total = 0

    FOR i = 1 TO 3
        INPUT course
        INPUT score

        WHILE score < 0 OR score > 100
            PRINT "Invalid score. Enter a score between 0 and 100."
            INPUT score
        END WHILE

        Total = Total + score

        IF score >= 80 THEN
            Grade = "A"
        ELIF score >= 70 THEN
            Grade = "B"
        ELIF score >= 60 THEN
            Grade = "C"
        ELIF score >= 50 THEN
            Grade = "D"
        ELSE
            Grade = "F"
        END IF

        IF score >= 50 THEN
            Result = "PASS"
        ELSE
            Result = "FAIL"
        END IF

        PRINT course, score, Grade, Result
    END FOR

    AVERAGE = Total / 3
    PRINT("Average: ", AVERAGE)

    IF AVERAGE >= 50 THEN
        PRINT "Overall: PASS"
    ELSE
        PRINT "Overall: FAIL"
    END IF

END
