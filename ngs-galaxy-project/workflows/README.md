# Galaxy Workflow Exports

Once you've run a module's steps manually in Galaxy, you can capture the exact pipeline as a reusable workflow:

1. In Galaxy, go to your History for that module
2. Click the History options menu (☰ icon) → **Extract Workflow**
3. Name it (e.g. `module1-qc-classification`) and deselect any one-off/debugging steps
4. Click **Create Workflow**
5. Go to **Workflows** in the left sidebar → find your new workflow → click the dropdown → **Download** (saves a `.ga` file)
6. Place the downloaded `.ga` file in this folder

Anyone can then import your exact workflow into their own Galaxy account via **Workflows → Import → Upload a workflow** and re-run your full pipeline with one click.
