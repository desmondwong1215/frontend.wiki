<img width="1913" height="962" alt="Screenshot 2025-08-06 173518" src="https://github.com/user-attachments/assets/aef05a7d-cb83-4efd-912f-25c84d22030b" />

# Main Features
## Add new code block (We have removed the original version, which needs to add a new code block via `Markdown`)
1. Each code block is either in `Markdown` or `Source`.
2. Select `env` and the version of `Source`
3. Enter the code and click `Save`.
### How it was done
```
const defaultContent: StoryCell[] = [
  {
    // id: 0,
    index: 0,
    isCode: true,
    env: 'iterFib',
    content: `function print(message) {
  display(message);
}
draw_data(list(1, 2, 3, 4));
display("hello world1");
`
  },
  {
    // id: 1,
    index: 1,
    isCode: false,
    env: '',
    content: `# Header 1
## Header 2
paragraph
\`\`\`\`
\`\`\`{source}
print("hello world")
\`\`\`
\`\`\`\`
`
  }
];
```
The code blocks in each story is stored as a list of `StoryCell`. You can make an edition to the list, and update the database. 

# Edit code block
1. In edit mode, you can double-click the `Markdown` code block to make amendments. 
2. When you hover over each code block, a cluster of button will be shown. There are `Move Up`, `Move Down`, `Insert Top`, `Insert Bottom`, `Cancel`, and `Delete`.
> * `Move Up`: Move the code block upward by one. (No changes if it is the top-most code block).
> * `Move Down`: Move the code block downward by one. (No changes if it is the bottom-most code block).
> * `Insert Top`: Insert a new code block above the current code block.
> * `Insert Bottom`: Insert a new code block below the current code block.
> * `Cancel`: Cancel `Insert Top` and `Insert Bottom`.
> * `Delete`: Delete the current code block.
3. You can drag and drop the code block the change its position in the story.

## Add new environment
1. At the top of the page, you can enter the name of a new environment, we will call it `env`, and select a version of `Source` for it. 
2. Each code block in `Source` will have an `env`. Different code blocks can share the same `env`, thus they share the same state of all variables in that environment.
3. At each code block in `Source`, you can change the `env`. However, if you change the version of `Source` of the env, every code block using the same `env` will be affected.
### How it was done
```env:
  iterFib:
    chapter: 2
    variant: default
  recuFib:
    chapter: 4
    variant: default
  rune:
    chapter: 4
    variant: default`;
```
This header is stored as a string in the `BackendAccess.ts`. You can change or use the `env` by changing this string.

## How to run the stories
All stories in the same `env` need to be run in sequence to have an expected result, as all their variables share the same states. You can press the `Reset` at the top right corner of the code block to reset the state of all variables.

# TODO
## Connect to backend
`Stories` have a separate backend from the Source Academy. This version of `Stories for Source Academy` had not been connected to the backend yet. Thus, all the changes will not be updated in the database.

## `Stories` from prof
Have a separate page of `Stories`, which are shared from the professor and are available for every student, TAs, and professors in the same course.

## Fix the bugs in `Data Visualizer`, `Stepper`, and `CSE machine` 
These tools are not working as expected under some circumstance. 