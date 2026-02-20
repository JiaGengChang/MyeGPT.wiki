Current as of 20 Feb 2026

## "Chunk" your question
* Ask things step by step to avoid overwhelming the agent.
* Suppose you want to find all genes that are differentially expressed in patients treated with VRD.
1. Option 1: One-shot prompt
> "Find all genes that are differentially expressed in patients treated with VRD."
* Realistically, the agent will most likely crash as it can only think 50 steps.
2. Option 2: Divide-and-conquer
> 1. "Find the list of patients treated with VRD (VRD), and the list of patients treated with other therapies (OTHR)."
> 2. "Suppose my gene of interest is NFkB. Perform Wilcox rank sum test on the log2tpm expression values between VRD and OTHR.
> 3. "Save the test results to VRD-OTHR-NFkB.csv"
> 4. "Now I want to perform wilcox rank sum test on all genes. Do it one gene at a time. In each step, save the results to VRD-OTHR-[XXX].csv, where [XXX] is the gene symbol.
* Do you see the difference? The agent is more likely to return something meaningful in the second style of prompting. 

## How to save results

* Prompt: "save the results to a file and generate a link to download it"

* Sometimes, the file is already saved but to a random path e.g., `result/result_6e8571cf.csv`. You can see the path in the tool result or AI response. 

* To access this file, open a new browser tab and navigate to "https://chat.myegpt.com/result/result_6e8571cf.csv".

* Alternatively, prompt "save the results file as [your-desired-result-path.csv] and generate a download link"

## How to edit the plot

* Suppose you want to make a publication-quality plot. You can prompt MyeGPT to iteratively adjust the plot to your needs.

* The plotting engine is Pyplot from matplotlib. [Official Pyplot Documentation](https://matplotlib.org/3.5.3/api/_as_gen/matplotlib.pyplot.html)

* Typical prompts include "Re-plot and increase DPI to 300", "Re-plot and save figure as 8 by 6 inches", "Re-plot using [my-desired-color-map]" [key word: re-plot]

* Refer to the anatomy of matplotlib figure below, to know which terms to use:

<img width="1080" height="auto" alt="anatomy of a matplotlib figure" src=https://github.com/user-attachments/assets/8295fee3-0fa2-436b-8137-0a32d38b1498 />

* E.g., "Re-plot with larger axis tick labels, legend position on bottom-left"

* Refer to the names of the matplotlib color maps below:

<img width="1080" height="auto" alt="colormaps" src="https://github.com/user-attachments/assets/d1a0a769-c140-4320-9797-42f1e7263d8c" />


