# Tutorial: Investigating a Salmonella Outbreak

This tutorial demonstrates many of the features of EIAnalysis by working through a real epidemiologic investigation scenario. We will use **Salmonellosis**, one of Epi Info's classic sample datasets, which describes a fictional Salmonella outbreak at a company picnic. Our goal is to identify which food was responsible for making people ill.

Along the way we will load data, run descriptive analyses, create new variables, and use regression tools — the same steps an epidemiologist would take in a real outbreak investigation.

---

## Step 1 — Start the Application

When you first open EIAnalysis, the application displays the **Load Data File** screen. No data has been loaded yet.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/Start.jpg" width="700" alt="EIAnalysis at startup, showing the Load Data File screen">

The interface is simple: a **Choose file** button to select a JSON data file from your computer, and a **Load File** button to load it into the working dataset. Once data is loaded, the analysis tools become available in the left sidebar.

---

## Step 2 — Load the Salmonellosis Dataset

Click **Choose file**. Your operating system's file picker will open. Navigate to the `sample_data` folder inside the EIAnalysis project directory and select **Salmonellosis.json**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FileNavigator.jpg" width="700" alt="File picker showing Salmonellosis.json selected in the sample_data folder">

After selecting the file, its name appears next to the **Choose file** button, confirming your selection.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/FileChosen.jpg" width="700" alt="Load Data File screen with Salmonellosis.json chosen">

Click **Load File**. The application loads the dataset and displays the **File Summary**.

<img src="https://raw.githubusercontent.com/zfj4/EIAnalysis/main/screenshots/DataLoaded.jpg" width="700" alt="EIAnalysis after loading Salmonellosis.json, showing the File Summary and sidebar">

The File Summary shows that Salmonellosis.json contains **309 rows** and **86 columns**. All 86 variable names are displayed as tags so you can quickly see what data is available — demographic variables like `Age`, `Sex`, and `DOB`; illness indicators like `Ill`, `Fever`, `Diarrhea`, and `Vomiting`; and a food exposure variable for each item served at the picnic, such as `ChefSalad`, `EggSaladSandwich`, `GrilledChickenSandwich`, and many more.

The left sidebar is now populated with two sections:

- **Management** — tools for filtering rows and creating or updating variables
- **Analyses** — Frequencies, Tables, Means, Linear Regression, Logistic Regression, and Log-Binomial Regression

We are ready to begin the investigation.

---

*More steps coming soon.*
