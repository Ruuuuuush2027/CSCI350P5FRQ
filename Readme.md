## Data Bricks Project 5 FRQ

<i>We previously used Databricks Community Edition to complete this assignment. However, because Databricks Community Edition is unreliable, we are switching to Google Colab to complete the FRQ, and the code will be the same. You must still solve the FRQ yourself — only the PySpark setup is provided to save you time.</i>

**Watch this video tutorial to see how to run FRQ on a sample shakespeare.txt with stop words. You can find the corresponding logic in code_for_reference.ipynb:**

[https://usc.zoom.us/rec/share/h1A7JGWG80hz71V0atrLwmxKd78qFftyosNXCzIbFWkNi_ENZB_9NZNZ_RkB4MKM.nw8hVQmvodF8_hDI?startTime=1733344260000](https://usc.zoom.us/rec/share/h1A7JGWG80hz71V0atrLwmxKd78qFftyosNXCzIbFWkNi_ENZB_9NZNZ_RkB4MKM.nw8hVQmvodF8_hDI?startTime=1733344260000)

## To Start:

1. Download https://www.gutenberg.org/files/5200/5200-0.txt
2. Open the CSCI350_FRQ_Colab_Starter.ipynb file, which you can find in this repository.
3. Open it in Google Colab
    - Go to https://colab.research.google.com/
    - Click File → Upload Notebook.
    - Select the CSCI350_FRQ_Colab_Starter.ipynb file you downloaded.
4. Follow the Starter Notebook (CSCI350_FRQ_Colab_Starter.ipynb)
    - The starter sets up PySpark and loads Kafka’s The Metamorphosis text file for you.
    - Run the wordcount part of the notebook code (do not remove stopwords) on Kafka's book.
    - Use `display(dataframename.sort("word"))` and change `dataframename` with the data frame you use.
    - Use `dataframename.write.mode("overwrite").csv('export_dir', header=True)` to save your results. Change `dataframename` with the data frame you use
5. Export the CSV
    - After completing your code, the final DataFrame should be written to a file called <b>export.csv</b>
    - To download the CSV
        - In Colab, click the folder icon on the left sidebar.
        - Find your export.csv folder (it contains a .csv file inside).
        - Download the .csv file.
6. Run Tests
    - Submit the downloaded file as <b>export.csv</b> into your repo, should be on the same level as <b>read_test.py</b>
    - Run <b>read_test.py</b> to autograde your output. If it prints "TEST PASSED," you are good to go. We will compare this file against our original copy, and modifying this read_test.py file will result in ZERO.
    - Push your repo, make sure it contains export.csv and your completed ipynb notebook.
  
# HAVE FUN!
