### Categorize datasets without the need for model training or label data
* zero shot prompting

1. assign categories delta_label is True, delta_label is False

2. pass the dataframe as a CSV to the model

### The Prompt

`prompts = []`

`prompts.append(f"Here is a list of opinions : \n\n  Opinion { opinion } is defined as delta: { delta_label }\n\n")`

`prompts.append(f"predict if each row of the csv is delta:true or delta:false"\`
               `f"then explain why you came at this prediction ? \n\n {csv_as_str} \n\n")`

