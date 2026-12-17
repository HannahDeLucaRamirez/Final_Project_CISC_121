# Final_Project_CISC_121

**Step 1: Choosing a Problem and an Algorithm**

I chose the _Shuttle Stop Crowd Ranking_ problem because it is a problem that I encounter every day due to the high volume of students who travel from West Campus to Main each morning. The merge sort algorithm fits my chosen problem because it is a stable sort, and it guarantees a time complexity of O(n log n) regardless of how many bus stops or passengers are input; though it may take longer and need more memory storage, it allows consistency to be at the forefront. 

The preconditions for this app to run are numerical values for the number of passengers at each bus stop; there must be more than 0 passengers entering the bus, and all six bus stops must be included. 

When this program is launched, the user will see six text boxes with prompts to enter the estimated number of passengers at each designated bus stop terminal, a button to reset the text boxes, and a button to analyze the passenger demand. When analyzed, it will rank the bus stops from highest to lowest number of passengers and show the merge sort steps it took to sort the inputs. Finally, at the bottom of the page, it shows a visualization of the passenger demand using a horizontal bar graph. This allows the user to easily see the relationship between every bus stop's passenger count.

**Step 2: Planning Using Computational Thinking**

**Decomposition:** The smaller steps that form my chosen algorithm are that the program takes the input data and splits it in half until each numerical value is separated; then it compares and merges the values into the correct order one at a time until the final two halves are merged. With the newly sorted values, the program creates a numbered ranking from highest value to lowest. Finally, it uses this ranking to display both a visual and numerical representation of the data

**Pattern Recognition:** This program repeatedly reaches, compares, and orders values using logical operators and compares the first index of each value; if it is the same, it moves to the next index until it finds the largest value. It continues this until all the values are sorted. It may have to complete this pattern up to 16 times in the worst case, O(n log n).

**Abstraction:** The details of the process that should be shown to the user are the values that need to be input into the program for it to run and analyze the proper data sets, the brief pseudocode step-by-step process of the merge sort, and the final outputs of the process: the final ranking of bus stops and the final visualization. The details that should be discarded are the deeper mathematical comparisons used, app design preferences and settings, as well as the background information needed to be able to run the program and app: the packages used, conditions, and imported structures.

**Algorithm Design:** 

Input --> processing --> output will flow to and from the user through many designated steps: 

_Input:_ Simply instructs the user to enter the numerical values of the estimated number of passengers at each bus stop and supplies easily identifiable buttons to determine the next step: reset input values or analyze passenger demand 

_Processing:_ While hiding the more complex sorting algorithm in the program, it continues to show the user a more simplified pseudocode version of the sorting steps. This allows the user to understand what the program is doing 'behind the scenes'.

_Output:_ To allow the user to visualize the ranking of bus stop passenger quantities, the program outputs the numerical ranking of bus stops from highest passenger count to lowest, as well as creating a bar chart that makes it easy to visually identify the highest flow of passengers and the relationship between them.

<img width="490" height="625" alt="image" src="https://github.com/user-attachments/assets/a5e8c807-212e-478b-abd4-06cc86791d61" />

# Project Links
Project Application Launch Link: [https://fd131f3cfbff071dec.gradio.live ](https://9f25c058fa11ef3eb0.gradio.live)
Running the Program: [CISC_121_Final_Project_Run.zip](https://github.com/user-attachments/files/36242562/CISC_121_Final_Project_Run.zip)
In this run, I tested false estimated numbers to see if the program returns accurate results; it successfully sorted and displayed the user input.

# AI & Author Declaration 
Microsoft. (2026). Microsoft Copilot [Large language model]. https://copilot.microsoft.com
I used AI to help me with formatting the visual aspect of my application as well as asking questions I had about the software. I also used it to test different user inputs and edge cases. Finally, AI helped me add comments to my code to ensure easy readability 

# Set up and Run Instructions 
Step 1: Enter your estimated shuttle stop values into the corresponding text boxes, or use the arrows to add/subtract the value 
Step 2: Click the 'Analyze Passenger Demand' button 
Step 3: View the steps shown by the sorting algorithm and the bar chart showing the shuttle stop with the highest passenger demand 

# Testing Documentation
Proper values inputed: <img width="1827" height="725" alt="image" src="https://github.com/user-attachments/assets/9e2031b8-9746-483e-8fb4-b743bcfc0a65" />
Negative values inputed: <img width="1828" height="685" alt="image" src="https://github.com/user-attachments/assets/5d3f4ae3-429e-4376-af6d-37f0bd85bb4f" />
Empty estimate box: <img width="1827" height="680" alt="image" src="https://github.com/user-attachments/assets/18efe509-1aec-4893-989c-8a899e6207a2" />


