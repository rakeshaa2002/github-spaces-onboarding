# github-spaces-onboarding
# GitHub Codespaces Onboarding Documentation

## 1. Prerequisites
- A **GitHub account** (personal or organization).  
- Access to the **repository** where you want to create a Codespace.  
- Recommended: Modern web browser (Chrome, Firefox, Edge).  

---

## 2. Enable Codespaces for Your Account
Codespaces is **enabled at the account or organization level**, not inside individual repository settings.  

### Steps:
1. Click your **profile picture** (top-right corner) → **Settings**.  
2. In the left sidebar, click **Codespaces**.  
3. Configure your preferences:  
   - **Dotfiles** (optional) – automatically install your dotfiles in Codespaces.  
   - **Secrets** – add environment variables for your Codespaces.  
   - **GPG verification** – enable commit signing.  
   - **Editor preference** – VS Code, VS Code Web, or JupyterLab.  
   - **Idle timeout & retention period** – set defaults for Codespace lifetime.  
   - **Region** – set default compute region.  
4. Once complete, Codespaces is now **enabled for your account**.  

> ⚠️ Note: If the repository belongs to an **organization**, Codespaces must also be enabled in **Organization Settings → Codespaces**.  

---

## 3. Creating a Codespace
1. Go to the repository you want to work on.  
2. Click the green **`Code` button** (top-right).  
3. In the popup, select the **Codespaces tab**.  
4. Click **“Create codespace on main”** (or your desired branch).  
5. GitHub will open a cloud-based VS Code environment. 🚀  

---

## 4. Verifying Codespaces
- After creating a Codespace, the **Codespaces tab** should appear in any repo you own under the **Code button**.  
- If it does not appear, check:  
  - Your GitHub plan supports Codespaces.  
  - Organization admin has enabled Codespaces (for org repos).  

---

## 5. Additional Tips
- **Dotfiles**: Store your configuration files in a public/private repo to automatically configure new Codespaces.  
- **Secrets**: Keep environment variables secure for testing APIs or credentials.  
- **Editor choice**: Use VS Code Web for quick browser editing or full VS Code for advanced extensions.  
- **Idle timeout**: Set shorter values to save compute usage if inactive often.  
