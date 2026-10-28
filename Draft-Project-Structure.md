Welcome to the 2007_tag_task_1 wiki!

Project Structure
├── app.r                    # Main entry point - sources and runs the app
├── R/
│   ├── global/
│   │   ├── global.r        # Libraries, options, and function loading
|   |   ├── data/           # Csvs 
│   │   └── functions/      # Custom functions organized by category (FUTURE)
│   ├── server/
│   │   └── server.r        # Server logic
│   └── ui/
│       ├── ui.r            # Main UI definition
│       └── pages/          # Individual page/tab components (optional)
├── www/                    # Static assets (CSS, JS, images) (FUTURE)
├── renv.lock               # Package dependencies (FUTURE)
└── structure               # This file


Getting Started
- Install dependencies: Run renv::restore() to install packages from the lockfile
- Run the app: Execute shiny::runApp() or click the "Run App" button in RStudio/Positron
- Edit the UI: Modify R/ui/ui.r to add tabs and content
- Add server logic: Update R/server/server.r with reactive expressions and observers
- Add functions: Create custom functions in R/global/functions/ and uncomment the loading code in global.r

Development Tips
- Keep global.r clean by loading functions from separate files
- Organize UI components in R/ui/pages/ if the app grows
- Use reactive values and observers for state management
- Test components incrementally as you build