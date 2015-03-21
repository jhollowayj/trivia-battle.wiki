PHASE 1<br>

When website is accessed, there are 2 text boxes for a username and password(this is placeholder for login system) as well as 5 text boxes (1 for question 4 for answers, the first answer box being the correct one). When "Start" button is pushed to start game, the username and password are sent to server as JSON<br>


<pre>
//GET, will get the questions with this GET
{
    "username": "JohnDoe",
    "password": "mydogsnameissteve"
}
</pre>

The server will then send 6 questions to the client as this:<br>

<pre>
{
   
   "question1":{
        "ID":"9",
        "Question":"What is the your name?",
        "AnswerA": "Sir Galahad of Camelot",
        "AnswerB": "Sir Lancelot",
        "AnswerC": "King Arthur",
        "AnswerD": "Tony Stark"
    },
     "question2":{
        "ID":"10",
        "Question":"What is your quest?",
        "AnswerA": "To seek the holy grail",
        "AnswerB": "To get this lab done",
        "AnswerC": "To become Ironman",
        "AnswerD": "Get get 6 bushels of moon herbs"
    },
    "question3":{
        "ID":"11",
        "Question":"What is your favorite color?",
        "AnswerA": "Blue",
        "AnswerB":"Red",
        "AnswerC":"Blue...no YELLLOOWWWWWW",
        "AnswerD":"Green"
    }
    //this continues for 6 questions
}
</pre><br>

After each question, this is sent in response

<pre>
//POST, nothing given back until last question
{
    "username": "JohnDoe",
    "Correct": "true"
}
</pre>

If "Submit Question" is clicked, then Json is sent to the server as this:

<pre>
//POST, nothing given back
{
     "SubmittedQuestion":{
          "Question": "//QuestionText",
          "AnswerA" : "//CorrectAnswer",
          "AnswerB" : "//IncorrectAnswer",
          "AnswerC" : "//IncorrectAnswer",
          "AnswerD" : "//IncorrectAnswer"
     }
}
</pre>
