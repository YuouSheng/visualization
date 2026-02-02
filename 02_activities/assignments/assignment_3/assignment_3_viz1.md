## Assignment 3: Visualization 1: Top Languages Used by Survey Respondents

    > Link to the dataset:

https://open.toronto.ca/dataset/multilingual-policy-language-survey/
    
    > What software did you use to create your data visualization?

This visualization was created using Python, specifically the pandas, matplotlib, and seaborn libraries, within a Jupyter Notebook environment.

    > Who is your intended audience? 

The intended audience includes City of Toronto policymakers, public service designers, and community advocates interested in language access and multilingual service provision. It is also relevant for researchers studying linguistic diversity in urban settings.
    
    > What information or message are you trying to convey with your visualization? 

This visualization shows the distribution of languages used by survey respondents, highlighting which language groups are most represented in the Multilingual Policy Language Survey. The goal is to demonstrate the linguistic diversity of respondents and to contextualize whose voices are most visible in the dataset.
  
    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

Several design principles were applied:
1. A horizontal bar chart was chosen to improve the readability of language labels.
2. Languages were sorted by frequency, allowing for quick comparison.
3. A single, neutral color palette was used to avoid implying hierarchy or value judgments.
4. Clear axis labels and a descriptive title were included to make the chart interpretable without additional context.
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

This visualization is fully reproducible. All data cleaning, aggregation, and plotting steps are included in the Python code appendix. Anyone with access to the dataset and the notebook can regenerate the visualization.

    > How did you ensure that your data visualization is accessible?

Accessibility was considered by using high-contrast colors, avoiding reliance on color alone to convey meaning, and including clear text labels and a readable font size.
    
    > Who are the individuals and communities who might be impacted by your visualization?  

This visualization represents linguistic communities in Toronto. It may impact language-minority communities, particularly those underrepresented in the survey, by revealing whose perspectives may be less visible in policy consultations.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

Only the Language column was used. Other survey questions were excluded to keep the visualization focused on linguistic representation rather than service usage or attitudes.
    
    > What ‘underwater labour’ contributed to your final data visualization product?

Significant unseen work included: inspecting column names and data structure, cleaning missing values, verifying that language labels were consistent, and iteratively adjusting the plot for clarity and scale.