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

### Frontend requirements

### Backend requirements

### User stories

### Ending notes

