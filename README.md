# Brand Image Prompt Builder

## What this is

The Brand Image Prompt Builder is an internal web tool that helps the marketing team generate on-brand ChatGPT Images 2.0 prompts through a guided form. Instead of writing prompts from scratch — which produces inconsistent results — the tool walks users through a set of curated dropdowns aligned with the brand's photography standards and the industries the company serves. It assembles a fully formatted prompt in real time, ready to copy and paste into ChatGPT. No image generation happens inside the app.

---

## How to run it locally

1. Download or clone the `brand-prompt-builder` folder to your Mac.
2. Open **Terminal**, navigate to the folder, and run a simple local server:

   ```bash
   cd path/to/brand-prompt-builder
   python3 -m http.server 8080
   ```

3. Open your browser and go to `http://localhost:8080`.

> **Why not just open `index.html` directly?**  
> The app loads `config.json` via `fetch()`, which modern browsers block when running from the local file system (`file://` URLs) due to security restrictions. A local server (one command, built into macOS) avoids this. Alternatively, Chrome can be launched with the `--allow-file-access-from-files` flag, but the local server approach is cleaner.

---

## How to update the dropdown options

All dropdown content — industries, roles, actions, environments, moods, placements, and everything else — lives in `config.json`. You do not need to touch `index.html` to update content.

1. Open `config.json` in any text editor (TextEdit, VS Code, BBEdit, etc.).
2. Find the array you want to update. For example, to add a new mood option, find the `"moods"` array and add your entry.
3. Save the file.
4. Refresh your browser. The changes load immediately.

If you are updating hosted content (Azure Static Web Apps or GitHub Pages), re-upload or push the updated `config.json` file. No code changes or redeployment of `index.html` required.

**Tips for editing `config.json`:**
- Maintain valid JSON. Each string should be in double quotes, items separated by commas, no trailing comma after the last item in an array.
- To add a new industry role, find the relevant industry object in the `"industries"` array, then add an object with `"label"` and `"actions"` keys to its `"roles"` array.
- To add a new environment for an industry, add a string to that industry's `"environments"` array.
- The `"brandStyleCard"` and `"lockedConstraints"` strings are used verbatim in every prompt. Edit them only if the brand template has officially changed.

---

## How to deploy to Azure Static Web Apps

Azure Static Web Apps has a free tier that covers this use case.

1. **Push the project to GitHub.**  
   Create a new repository (can be private) and push the `brand-prompt-builder` folder contents to it. The repo root should contain `index.html`, `config.json`, and `README.md`.

2. **Create a Static Web App in Azure.**  
   - Go to the [Azure Portal](https://portal.azure.com).
   - Search for **Static Web Apps** and click **Create**.
   - Choose your subscription and resource group (or create one).
   - Give it a name (e.g., `brand-prompt-builder`).
   - Under **Hosting plan**, select **Free**.
   - Under **Deployment details**, choose **GitHub** and authorize Azure to access your account.
   - Select your repository and branch (usually `main`).
   - Under **Build presets**, select **Custom**.
   - Set **App location** to `/` (or the subfolder if the files are in one).
   - Leave **API location** and **Output location** blank.
   - Click **Review + Create**, then **Create**.

3. **Wait for the deployment.**  
   Azure will add a GitHub Action to your repository automatically. The first deploy runs within a few minutes. You can monitor it in the **Actions** tab of your GitHub repo.

4. **Get your URL.**  
   Back in the Azure Portal, open the Static Web App resource. The **URL** field shows your live address (e.g., `https://lively-sand-abc123.azurestaticapps.net`). That's your app.

5. **Custom domain (optional).**  
   Under **Custom domains** in the Azure Portal, you can point a company subdomain at the app (e.g., `tools.yourcompany.com`). This requires a DNS change coordinated with IT.

---

## How to deploy to GitHub Pages

GitHub Pages is a simpler alternative if there is no Azure presence yet.

1. **Push the project to a GitHub repository.**  
   The repo root should contain `index.html`, `config.json`, and `README.md`.

2. **Enable GitHub Pages.**  
   - Go to your repository on GitHub.
   - Click **Settings** > **Pages** (in the left sidebar).
   - Under **Source**, select **Deploy from a branch**.
   - Choose `main` (or `master`) and `/ (root)`.
   - Click **Save**.

3. **Wait 1-2 minutes.**  
   GitHub will build and publish the site. Refresh the Pages settings page — a green banner will appear with your URL (e.g., `https://yourorg.github.io/brand-prompt-builder/`).

4. **That's it.**  
   The app is live. To update content, push a new `config.json` to the same branch. GitHub Pages redeploys automatically within a minute or two.

> **Note:** If your GitHub repository is private, GitHub Pages requires a paid GitHub plan (Teams or Enterprise). If you want to keep the repo private and use free hosting, use Azure Static Web Apps instead.

---

## How to embed in SharePoint

Once the app is hosted (on Azure Static Web Apps or GitHub Pages), you can embed it in any SharePoint Modern Page.

1. **Open the SharePoint Modern Page** where you want to embed the tool.
2. Click **Edit** to enter edit mode.
3. Click the **+** to add a new web part and search for **Embed**.
4. Select the **Embed** web part.
5. Paste your hosting URL (e.g., `https://lively-sand-abc123.azurestaticapps.net`) into the **Website address or embed code** field.
6. Click **Publish** to save the page.

### Admin step required (one-time)

SharePoint restricts which domains can be embedded via iframe. A SharePoint admin needs to add your hosting domain to the allowed list:

- Go to the **SharePoint Admin Center** > **Settings** > **Pages**.
- Find the **HTML Field Security** or **Allow iframes from** setting (the exact label varies by tenant version).
- Add your domain (e.g., `azurestaticapps.net` or `github.io`).
- Save. This change applies tenant-wide and only needs to be done once.

### Fallback if iframes remain blocked

If embedding is not possible due to tenant policy, the team can access the app directly at its URL in any browser. Alternatively, you can upload `index.html` and `config.json` to a SharePoint document library and team members can open `index.html` directly — it will run in their browser from the library URL.

---

## Known limitations

- **No save or history.** The tool does not remember previous sessions. If you close the tab, your selections are gone. Copy the prompt before closing.
- **No authentication.** Anyone with the URL can access the tool. It is intended for internal team use only. Do not host it on a publicly indexed domain without access controls if that is a concern.
- **Single user at a time (per tab).** There is no shared session or collaboration mode. Each team member uses their own browser tab independently.
- **Prompt copy only.** The tool assembles and copies prompts. It does not generate images. The copied prompt must be pasted into ChatGPT (or another image generation tool) separately.
- **Config loaded at runtime.** The app requires a server to load `config.json`. Opening `index.html` directly from the file system (`file://`) will not work in Chrome or Safari without extra configuration. Use a local server or hosted URL.
