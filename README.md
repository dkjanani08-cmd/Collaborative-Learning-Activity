# Collaborative-Learning-Activity
## NAME : Janani , krithika 
## REG NO : 212225040142,212225040194
## **AIM**

To design and implement a menu-driven CGPA Calculator using **Flex and Bison** that accepts grades and credits for multiple semesters, calculates the GPA of each semester, and computes the final CGPA.

## **ALGORITHM**

1. Start the program and initialize the semester and CGPA calculation variables.
2. Display the menu with three options:
   - 1 – Add Subject
   - 2 – Next Semester
   - 3 – Finish Program
3. Read the user's menu choice using Flex.
4. If the user selects **1 (Add Subject)**:
   - Accept the subject grade and credit.
   - Recognize the grade and credit using Flex.
   - Pass the values to Bison using `yylval`.
   - Convert the grade into its corresponding grade point using `grade_to_point()`.
   - Store the weighted grade points and credits.
5. If the user selects **2 (Next Semester)**:
   - Calculate the current semester GPA using:

\\[ GPA=\frac{\sum(GradePoint\times Credit)}{\sum Credit} \\]

- Display the semester GPA.
- Add the semester's weighted points and credits to the overall totals.
- Reset the semester variables for the next semester.

6\. If the user selects **3 (Finish Program)**:

- Calculate the final CGPA using:

\\[ CGPA=\frac{\text{Total Weighted Grade Points}}{\text{Total Credits}} \\]

- Display the final CGPA.
- Terminate the program.

7\. Stop.

## program :

### 1. Flex Program 

```

%{
#include "expr_0142.tab.h"
#include <stdlib.h>
#include <string.h>
%}

%option noyywrap

%%

^[ \t]*1[ \t]*\r?\n    { return MENU1; }
^[ \t]*2[ \t]*\r?\n    { return MENU2; }
^[ \t]*3[ \t]*\r?\n    { return MENU3; }

"O"     { yylval.grade = strdup("O");  return GRADE; }
"A+"    { yylval.grade = strdup("A+"); return GRADE; }
"A"     { yylval.grade = strdup("A");  return GRADE; }
"B+"    { yylval.grade = strdup("B+"); return GRADE; }
"B"     { yylval.grade = strdup("B");  return GRADE; }
"C"     { yylval.grade = strdup("C");  return GRADE; }
"P"     { yylval.grade = strdup("P");  return GRADE; }
"F"     { yylval.grade = strdup("F");  return GRADE; }

[0-9]+  { yylval.credit = atoi(yytext); return NUMBER; }

[ \t\r]+    ;
\n          ;

.           { printf("Invalid input: %s\n", yytext); }

%%

```

### 2. Bison Program

```

%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int yylex(void);
void yyerror(const char *s);

int semester_number = 1;

float semester_points = 0;
int semester_credits = 0;

float total_points = 0;
int total_credits = 0;

int grade_to_point(char *grade)
{
    if (strcmp(grade, "O") == 0) return 10;
    if (strcmp(grade, "A+") == 0) return 9;
    if (strcmp(grade, "A") == 0) return 8;
    if (strcmp(grade, "B+") == 0) return 7;
    if (strcmp(grade, "B") == 0) return 6;
    if (strcmp(grade, "C") == 0) return 5;
    if (strcmp(grade, "P") == 0) return 4;
    if (strcmp(grade, "F") == 0) return 0;

    return -1;
}

void show_menu()
{
    printf("\n===== CGPA CALCULATOR =====\n");
    printf("1. Add Subject\n");
    printf("2. Next Semester\n");
    printf("3. Finish Program\n");
    printf("Enter choice: ");
}

void add_subject(char *grade, int credit)
{
    int point = grade_to_point(grade);

    if (point == -1 || credit <= 0)
    {
        printf("Invalid grade or credit!\n");
    }
    else
    {
        semester_points += point * credit;
        semester_credits += credit;
        printf("Subject added!\n");
    }

    free(grade);
}

void calculate_gpa()
{
    if (semester_credits == 0)
    {
        printf("No subjects entered!\n");
        return;
    }

    float gpa = semester_points / semester_credits;

    printf("Semester %d GPA = %.2f\n",
           semester_number, gpa);

    total_points += semester_points;
    total_credits += semester_credits;

    semester_points = 0;
    semester_credits = 0;

    semester_number++;
}

void calculate_cgpa()
{
    if (semester_credits > 0)
    {
        printf("Semester %d GPA = %.2f\n",
               semester_number,
               semester_points / semester_credits);

        total_points += semester_points;
        total_credits += semester_credits;
    }

    if (total_credits > 0)
    {
        printf("\nFinal CGPA = %.2f\n",
               total_points / total_credits);
    }
    else
    {
        printf("No subjects entered!\n");
    }
}
%}

%union
{
    char *grade;
    int credit;
}

%token MENU1 MENU2 MENU3
%token <grade> GRADE
%token <credit> NUMBER

%%

program:
    commands
    ;

commands:
    /* empty */
    | commands command
    ;

command:
    MENU1 GRADE NUMBER
    {
        add_subject($2, $3);
        show_menu();
    }

    | MENU2
    {
        calculate_gpa();
        show_menu();
    }

    | MENU3
    {
        calculate_cgpa();
        printf("\nProgram finished!\n");
        YYACCEPT;
    }
    ;

%%

void yyerror(const char *s)
{
    printf("Invalid input!\n");
}

int main()
{
    show_menu();
    yyparse();
    return 0;
}

```

## output:


<img width="1671" height="941" alt="output" src="https://github.com/user-attachments/assets/e895eadf-e7f3-4c2f-8535-de3ba0a6d695" />



## **RESULT**

Thus, the menu-driven CGPA Calculator was implemented successfully using Flex and Bison to calculate semester-wise GPA and final CGPA.
