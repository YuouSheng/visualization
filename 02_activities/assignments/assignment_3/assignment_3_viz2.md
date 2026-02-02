## Assignment 3: Visualization 2: Use of Google Translate for City Web Pages

    > Link to the dataset:

https://open.toronto.ca/dataset/multilingual-policy-language-survey/

    > What software did you use to create your data visualization?

This visualization was created using Microsoft Excel after exporting summary statistics generated in Python.

    > Who is your intended audience? 

The intended audience includes city communication teams, web accessibility planners, and decision-makers evaluating the effectiveness of machine-translation tools for public information.

    > What information or message are you trying to convey with your visualization? 

This visualization shows the proportion of respondents who did and did not use Google Translate to access City of Toronto web pages. The message is that while Google Translate is used by a notable minority, most respondents did not rely on it, suggesting that automated translation alone may not meet community needs.

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

Key design choices included:
1. A simple two-bar chart to emphasize comparison.
2. Percentages labeled directly on bars to reduce cognitive load.
3. A limited color palette with sufficient contrast.
4. A clear title and y-axis labeled in percentages.
5. Excel was chosen intentionally to demonstrate how non-programmatic tools can still produce clear, effective visualizations.

   > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 

Excel is not fully reproducible in the same way as code-based tools such as Python, as visual outputs depend on manual steps taken by the user. However, reproducibility was ensured by first computing all summary statistics (counts and percentages) in Python and documenting them clearly. Because the underlying data transformations are preserved in the Python code appendix, the Excel visualization can be recreated using the same documented percentages. This approach represents a deliberate trade-off between strict reproducibility and accessibility, acknowledging Excel’s limitations while maintaining transparency in the analytical process.

    > How did you ensure that your data visualization is accessible?

The chart avoids red–green color combinations that may be difficult for viewers with color vision deficiencies. Large labels and a simple two-bar structure were used to reduce cognitive load and make the chart easy to interpret. Additionally, the visualization remains legible when printed in grayscale, ensuring that the information is accessible across different formats and viewing conditions.
    
    > Who are the individuals and communities who might be impacted by your visualization?  

This visualization is directly relevant to non-English-speaking residents, newcomers, and individuals who rely on translated public information to access City of Toronto services. By highlighting reliance on Google Translate, the visualization has implications for how the City allocates resources between automated translation tools and human-provided language services. 

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

Only responses to the specific survey item concerning the use of Google Translate for City web pages were included in this visualization. Other translation and interpretation services were intentionally excluded to maintain a clear and focused message. 
    
    > What ‘underwater labour’ contributed to your final data visualization product?

These included identifying the correct survey column among many similarly labeled variables, handling missing values appropriately, converting binary responses into meaningful percentages, and ensuring consistency between the Python-generated statistics and the Excel-based chart. These preparatory and verification steps, while not visible in the final product, were essential to producing an accurate and trustworthy visualization.