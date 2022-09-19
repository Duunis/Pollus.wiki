# Meetings

## Backlog tunking (19.9.2022)

Team members present: Aaro Toivonen, Janne Vanhanen, Mikko Wrightson

### Database requirements
As a database we will use Cloudflare's kv (key-value store). As of now database consists of 2 different entities. 
Entities are as follows:
* QUIZ
  * QUIZ and all the data including widget data
* QUIZ_SUBMISSION
  * User submitted quiz submission

#### Data structure
All Id's presented in the data structures are uuidv4's.
Data is presented in TS interface format.

##### QUIZ
```ts
{
  id: string,
  title: string,
  questions: Array<Question>,
  adminKey: string,
  _ct: number,
  _md: number
}
```

###### Question
```ts 
{
  id: string,
  question: string,
  answers: Array<Answer>,
  widgets: Array<Widget>
}
```

###### Answer
```ts
{
  id: string,
  answer: string,
  isRight: boolean
}
```

###### Widget
```ts
{
  type: 'CODE',
  value: string,
  language: string
} | {
  type: 'IMAGE',
  value: string
} | {
  type: 'VIDEO',
  value: string
}
```

##### QUIZ_SUBMISSION
```ts
{
  id: string,
  quizId: string,
  answers: Array<Answer>,
  _ct: number
}
```

###### Answer
```ts
{
  id: string,
  questionId: string,
  answerId: string
}
```

#### Access patterns
We should be able to access the quiz and it's submission with ID. In case admin wants to receive all question submissions etc. adminKey is compared after the fetch.

Key | Entity Type | Contains
-- | -- | --
quiz#\<ID> | quiz | adminKey, questions, ...
quiz#\<ID>#submission#\<SUBMISSION_ID> | quiz_submission | id, answers, ...

### Features
* Accessibility should be top notch
  * Able to use it without eyes
* User should be able to create a quiz
  * User should be able to add x amount of questions
  * User should be able to add 1-4 possible answers
  * User should be able to add image, video or formatted code blocks to the questions
* User should be able to share the quiz to other users
* User should be able to edit the quiz later
* User should be able to view quiz results
* User should be able to play quiz

### Ending notes
Let's create issues based on the requirements and planned out data structures.

