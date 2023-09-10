## Questions
These are high-level questions that I encounter when doing this work. Maybe Therye, outstanding, maybe I update with answers

**Q:** _What parts of the experiment should I test with LLMs_

**Q:** _Could the LLMs be improved by adjusting for length_

## Assignment
1. ### use large language models to measure the interaction dynamics
    * the study found that a challenger who enters the fray before another tends to have a higher likelihood of changing the OP’s opinion
    * the study found that extended conversations reduce the likelihood of op conversion
    * the study found that the more participants there are in an effort to convince the op the more likely 

2. ### use large language models to predict which of two similar counterarguments will succeed in changing the same view
    * study found that style features and interplay features have predictive power
    * The feature with the most predictive power of successful persuasion is the dissimilarity with the original post in word usage

3. ### use large language models to measure the malleability of the OP
    * the study found that the the style choices and interplay features have predictive power

## Task
### Naive Approach: Measure the predictive power of LLMs (with no cues) on OP Malleability
* describe the dataset to LLM
* feed LLM OP text and delta examples
* loop through and ask the LLM to predict-then-explain how it arrived at the answer

### Measure the Predictive Power of style on OP Malleability
* describe dataset to LLM
* ask LLM to analyze the style features of the OP then predict
* loop through and ask the LLM to predict-then-explain how it arrived at the answer

### Measure the Predictive Power of interplay on OP Malleability
* 

### Measure the Predictive Power of style and interplay on OP Malleability

