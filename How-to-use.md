<br>

# 🔧 How to Use

You can use this app in two ways:

- ✅ Create a standalone Shiny app

- ▶️ Run the Shiny script directly in R or RStudio

<br>


# 1. 🖥️ Create the Standalone Shiny App

### 📥 Step 1: Download the App Files

Download the contents of the app folder from:

🔗 [GitHub App Folder](https://github.com/sajanraju/SimDescStatApp/tree/main/app)

Make sure to save the following files in the same folder:

- ```app.R```

- ```create_app.R```

- ```make_app.sh```

### 💻 Step 2: Run the Setup

Open your terminal and run:

```

cd /path/to/downloaded/app   # Navigate to the folder
ls                           # You should see: app.R create_app.R make_app.sh


# Make the script executable (if needed)
chmod +x make_app.sh


# Run the setup script
./make_app.sh

```

If everything runs correctly, you'll see:

### ✅ App structure initialized successfully. You can run the launch.sh now

### 🚀 Step 3: Launch the App
Now, run the following to open the app:

````
./launch.sh
````

The app will open in a new window or browser.

ℹ️ You can launch the app anytime by rerunning ```./launch.sh```.

<br><br>


# 2. 📊 Use the App in R/RStudio

📦 Required R Packages

### Install these packages (only if not already installed):
```
install.packages(c("shiny", "shinyWidgets", "shinyBS", "DT", "dplyr", "bslib"))

# Optional (if missing)
# install.packages(c("readr", "readxl", "gtsummary", "ggplot2", "tools", "gt", "moments"))
```

### ▶️ Run the App

```
setwd("/path/to/downloaded/app") # Navigate to the folder

# Option 1: From R console
shiny::runApp("app.R")

# Option 2: Launch directly in browser
shinyApp(ui, server, options = list(launch.browser = TRUE))
```


## 🚧 Still facing issues setting up the app?

No worries! You can use the **online version** instead — just make sure your data is anonymized before uploading.

### 👉 [Launch Online App](https://sajancr.shinyapps.io/SimDescStat/)

> ⚠️ **Note**: Ensure your dataset does not contain any personally identifiable information (PII).