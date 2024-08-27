To fetch Questions data inside the Quiz, you have a couple of options:

1. **Include Questions DAO in QuizService**: 
   - In this approach, you directly inject the `QuestionsDao` into `QuizService`. This allows `QuizService` to fetch questions directly from the database when needed. This method is efficient as it reduces the dependency chain, but it slightly breaks the separation of concerns by mixing data access from different domains in one service.

2. **Call QuestionService from QuizService**:
   - Here, you would inject `QuestionService` into `QuizService`. `QuizService` would call `QuestionService`, which in turn uses `QuestionsDao` to retrieve the necessary data. This keeps the responsibilities more clearly separated, as `QuizService` remains focused on quiz-related logic, while `QuestionService` handles all question-related logic.

**Recommendation**:
- If you prefer to maintain a clear separation of concerns and follow a more service-oriented architecture, calling `QuestionService` from `QuizService` is a better approach. It keeps each service focused on its domain and promotes reusability.
- If you are concerned about performance or simplicity and the two services are tightly coupled, you might opt to directly include `QuestionsDao` in `QuizService`.
