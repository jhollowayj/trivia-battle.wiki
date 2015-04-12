<--<form name="submitQuestionForm">

<select name ="topics" onChange = "combo(this,'topic')">
 <div ng-repeat="t in topics">
            <option>  {{t.Title}} - {{t.Description}}</option>
        </div>
</select>


   <br>
            <span style="min-width: 150px;">Question: </span>
            <input type="text" name="input_q" ng-model="question.Text" required="true"><br>
            <span style="min-width: 200px;">Correct Answer: </span>
            <input type="text" name="input_q" ng-model="question.AnswerA" required="true"><br>
            <span style="min-width: 55px;">False Answer: </span>
            <input type="text" name="input_q" ng-model="question.AnswerB" required="true"><br>
            <span style="min-width: 55px;">False Answer: </span>
            <input type="text" name="input_q" ng-model="question.AnswerC" required="true"><br>
            <span style="min-width: 55px;">False Answer: </span>
            <input type="text" name="input_q" ng-model="question.AnswerD" required="true"><br>
            <button ng-click="showJSON()">Show JSON</button>
            <button ng-click="submitQuestion()">SubmitQuestion</button>
</br>
            <span>{{json}}</span>
        </form>
-->