
# 🔧 How to Use

You can use this app in two ways:

- Create a standalone desktop app, or

- Run the Shiny script directly in R or RStudio.


# 1. Create the Standalone App
Run the setup in R or RStudio

### - Download the contents of the app folder

https://github.com/sajanraju/SimDescStatApp/tree/main/app

Save both the files in one folder

### - Set your working directory in R:

```r
setwd("/path/to/downloaded/app")
source("create_app.R")

```
Then in your terminal, run the following command:

``` ./launch.sh ```

The app will open in a new window or in your browser.





# 2. Use the Shiny App in R/RStudio

📦 Requirements

Install these R packages:

```
install.packages(c("shiny", "shinywidgets", "shinyBS", "DT", "dplyr", bslib))

## Other packages you might need, if its not installed already
# install.packages(c("shiny", "readr", "readxl", "gtsummary", "ggplot2", 
#                   "dplyr", "DT", "tools", "gt", "moments"))
```

## ▶️ Run the App

```
# Set working directory to where app.R is saved
shiny::runApp("app.R")

# Or open in browser directly
shinyApp(ui, server, options = list(launch.browser = TRUE))
```

