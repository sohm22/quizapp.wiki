### `@ManyToMany` Annotation Explanation

The `@ManyToMany` annotation in your code defines a many-to-many relationship between the `Quiz` and `Question` entities. Here's what it implies:

1. **Multiple Quizzes Can Share the Same Questions:**
   - A `Quiz` can have multiple `Question` objects associated with it, and a `Question` can belong to multiple `Quiz` objects. This is why the relationship is many-to-many.

2. **Intermediate Join Table:**
   - In the database, this relationship is usually represented by a third table (often called a *join table* or *junction table*) that contains the foreign keys from both `Quiz` and `Question`. This table manages the associations between the two entities.

3. **Default Mapping:**
   - By default, Hibernate (the JPA implementation) will generate a join table with the names of the two entities and their respective primary keys as foreign keys. For example, the table might be named `quiz_question` with columns `quiz_id` and `question_id`.

4. **Bidirectional Relationship:**
   - If you have a `@ManyToMany` annotation on both sides (in both `Quiz` and `Question` classes), this would create a bidirectional relationship, meaning you can navigate from `Quiz` to `Question` and vice versa.

### Example

If you have two quizzes, "Quiz 1" and "Quiz 2," and three questions, "Question 1," "Question 2," and "Question 3," you could associate "Quiz 1" with "Question 1" and "Question 2," and "Quiz 2" with "Question 2" and "Question 3." In this case, "Question 2" would be shared between both quizzes.

---

Would you like to see an example of how to explicitly define the join table or other customization options?
