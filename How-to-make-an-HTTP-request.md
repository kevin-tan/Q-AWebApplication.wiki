#Use the different URLs found in the link below to make different HTTP requests
https://github.com/kevin-tan/Q-AWebApplication/wiki/REST-API-(updated-frequently)

##Step 1. Set up the app.module.ts:
Import the **services** and **components** that you are working with. Also, import the **HttpClientModule**.

`**import { QuestionsService } from "./questions.service";**`

`**import { HttpClientModule } from '@angular/common/http';**`

`@NgModule({`
  `declarations: [`
    `AppComponent,`
    `**questionComponent**`
  `],`
  `imports: [`
    `BrowserModule,`
    `**HttpClientModule**`
  `],`
  `providers: [**questionService,(insert additional services)**],`
  `bootstrap: [AppComponent]`
`})`

##Step 2. Create different requests in the service file & create an interface for the data you are getting
###Interface (question.ts)
`export interface Question {`
  `id: number;`
  `updatedTime: string;`
  `postedDate: string;`
  `message: string;`
  `author: string;`
  `votes: {`
    `id: number;`
    `upVotes: number;`
    `downVotes: number;`
    `totalVotes: number;`
  `},`
  `answerModel: Array<any>;`
`}`

###Service (question.service.ts)

`import { Injectable } from '@angular/core';`

`**//Import the HttpClient to make the Http requests**`
`**import { HttpClient } from "@angular/common/http";**`

`**//Import the Observable which retrieves the data as an observable**`
`**import { Observable } from "rxjs/Observable";**`

`**//Import the interface**`
`**import { Question } from "./question";**`

`@Injectable()`
`export class QuestionsService {`

  `**//URLs for using the different requests**`
  `**getQuestionURL = 'http://localhost:8080/questions';**`
  `**addQuestionURL = 'http://localhost:8080/user/1/questions';**`

  `**constructor(private http: HttpClient) { }**`

  `**//GET request**`
  `**getQuestions(): Observable<Question[]>{**`
    `**return this.http.get<Question[]>(this.getQuestionURL);**`
  `**}**`

  `**//POST request**`
  `**addQuestion(question: Question): Observable<Question>{**`
    `**return this.http.post<Question>(this.addQuestionURL, question);**`
  `**}**`

##Step 3. Using the services from the component (question.component.ts)

`import { Component, OnInit } from '@angular/core';`

`**//Import the interface and service**`
`**import { Question } from "./question";**`
`**import { QuestionsService } from "./questions.service";**`

`@Component({`
  `selector: 'app-questions',`
  `templateUrl: './questions.component.html',`
  `styleUrls: ['./questions.component.css'],`
`})`
`export class QuestionsComponent implements OnInit {`

  `**//Create an array of the Data you want to GET**`
  `**questions: Array<Question>;**`


  `**constructor(private questionsService: QuestionsService) { }**`

  `//The following methods are to GET the data`
  `**ngOnInit() {**`
    `**this.getQuestions();**`
  `**}**`
  `**getQuestions(): void {**`
    `**this.questionsService.getQuestions()**`
      `**.subscribe(questions => this.questions = questions);**`
  `**}**`

  `**//Method to add Data**`
  `**add(message: string): void{**`
    `**if(!message){return;}**`
    `**const newQuestion: Question = { message } as Question;**`
    `**this.questionsService.addQuestion(newQuestion)**`
      `**.subscribe(question => this.questions.push(question));**`
  `**}**`
`}`

##Step 4. Use it in the HTML file of the component (question.components.html)

`<p>`
  `questions works!`
`</p>`

`**<!-- For loop that loops through the question array to display each questions' information -->**`
`**<div *ngFor="let quest of questions">**`
  `**<p>id = {{quest.id}}</p>**`
  `**<p>message = {{quest.message}}</p>**`
  `**<p>Date = {{quest.updatedTime}}</p>**`
`**</div>**`

`<div>`
  `<label>Message:`
    `<input #message />`
  `</label>`

  `<!-- When the user clicks the button, execute the add() method from the component -->`
  `**<button (click)="add(message.value); message.value=''">**`
    `**add**`
  `**</button>**`
`</div>`

##In Construction