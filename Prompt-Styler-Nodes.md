# Overview
The prompt styler node comes with a folder inside the comfyui_HavocsCall_Custom_Nodes > nodes folder called "Styler Data".

Inside this folder are `json` files outlining different ways to style your prompt. `Example.json` is already there to help guide you.

The styler node will replace `{prompt}` inside the `json` files with your prompt. Prompt Styler nodes can be chained together.
## Example
If I have a file called Model.json in the Nodes folder that looks like this:
```
[
    {
        "Name": "Pony",
        "Positive_Style": "score_9, score_8_up, score_7_up, {prompt}",
        "Negative_Style": "score_6, score_5, score_4, {prompt}"
    }
]
```
The positive prompt is:
```
beautiful scenery nature glass bottle landscape, , purple galaxy bottle,
```
The negative prompt is
```
text, watermark
```
The Prompt styler will output
```
Styled_Positive_Prompt: score_9, score_8_up, score_7_up, beautiful scenery nature glass bottle landscape, , purple galaxy bottle,
Styled_Negative_Prompt score_6, score_5, score_4, text, watermark
```
![image](https://github.com/user-attachments/assets/b835edbe-7236-48df-9470-27c312db8445)