# Tests of Canvas Batch Change Dates

## 2021-03-30
Scenario: in course settings now a participation option "Course" (where you set dates) or "Term" (where dates are based on the term dates). When courses are created they are automatically set to the "Term" date. Need to make sure that batch-change-dates works with this new setting option.

Conclusion: canvas-batch-change-dates works changing course dates to new dates or changing a term to course dates. 

### Testing Steps and Results
- using canvas-universal-env
- Course: 10456 (Alison Myers Sandbox)

1. Started as course dates

![](https://github.com/saud-learning-services/canvas-batch-change-dates/blob/main/imgs/test1_2021-03-30/1-original-course-date-settings.png)

2. Set new dates in start_end_courses - worked as expected

![](https://github.com/saud-learning-services/canvas-batch-change-dates/blob/main/imgs/test1_2021-03-30/2-first-settings-changed-to.png)

3. In Canvas set to "term" 

![](https://github.com/saud-learning-services/canvas-batch-change-dates/blob/main/imgs/test1_2021-03-30/3-set-to-term.png)

4. Try to change end date from script - worked as expected

![](https://github.com/saud-learning-services/canvas-batch-change-dates/blob/main/imgs/test1_2021-03-30/4-set-to-course-from-term.png)
