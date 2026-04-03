# n8n Cloud Setup - COMPLETE Step-by-Step Guide

## 📋 Prerequisites
- Gmail account (for sending emails)
- n8n Cloud account (free)
- Chrome/Browser

---

## STEP 1: Create n8n Cloud Account

### 1.1 Open n8n Website
1. Open **Chrome** or any browser
2. Go to: **https://n8n.io/cloud**

### 1.2 Sign Up
1. Click **"Get Started Free"** button
2. Choose signup method:
   - **GitHub** (Recommended - faster)
   - **Email** (You'll need to verify)
3. If GitHub:
   - Click "Sign up with GitHub"
   - Authorize n8n to access your GitHub
4. If Email:
   - Enter your email
   - Check inbox for verification email
   - Click verification link

### 1.3 Create Workspace
1. After login, you'll see **"Create Workspace"**
2. Enter workspace name: `Hospital Outreach`
3. Click **"Create Workspace"**
4. You'll see the n8n dashboard

---

## STEP 2: Connect Gmail Account

### 2.1 Go to Settings
1. Click **gear icon** (⚙️) in top-right corner
2. Click **"Credentials"** in left menu
3. Click **"New Credential"** button

### 2.2 Select Gmail
1. Search for **"Gmail"** or scroll down
2. Find **"Gmail OAuth2"** and click it
3. Click **"Sign in with Google"** button

### 2.3 Authorize
1. Select your Gmail account (or create new)
2. Click **"Allow"** for permissions:
   - Send emails
   - Access your name and profile
3. Credential name: `Gmail - Hospital Outreach`
4. Click **"Save"**

### 2.4 Verify Connection
1. You should see **"Gmail - Hospital Outreach"** in credentials
2. Green checkmark means it's connected! ✅

---

## STEP 3: Import the Workflow

### 3.1 Create New Workflow
1. Click **"Create Workflow"** button (big blue button)
2. You'll see an empty canvas

### 3.2 Import JSON
1. In the canvas, click **"Import from JSON"** (top-left menu)
2. A popup appears
3. Copy the JSON content from: https://gajanan8055.github.io/n8n-workflows/hospital-email-outreach.json
4. Paste into the text area
5. Click **"Import"**

### 3.3 Verify Nodes
You should see these 4 nodes:
1. ⏰ **Schedule Trigger** (purple clock icon)
2. 📋 **Get Next Lead** (code node)
3. 📧 **Send Email** (Gmail icon)
4. 🔔 **Notification** (bell icon)

---

## STEP 4: Configure Each Node

### 4.1 Configure Schedule Trigger
1. **Double-click** the Schedule Trigger node
2. Settings:
   - **Field:** Days
   - **Hours:** 24
   - **Field:** At hour
   - **Value:** 9 (for 9 AM)
3. Click **"Save"**

### 4.2 Configure Get Next Lead Node
1. **Double-click** the Get Next Lead node
2. You don't need to change anything
3. The code already has all 15 hospitals
4. Click **"Save"**

### 4.3 Configure Gmail Node
1. **Double-click** the Gmail node
2. Settings:
   - **Credential:** Select "Gmail - Hospital Outreach" (from dropdown)
   - **From:** Your Gmail should auto-fill
3. Click **"Save"**

### 4.4 Configure Notification Node
1. **Double-click** the Notification node
2. Currently set for Slack/Discord (optional)
3. Leave as is, or:
   - For **Email notification:** Change to Gmail node and send to yourself
4. Click **"Save"**

---

## STEP 5: Connect the Nodes

### 5.1 Verify Connections
The nodes should already be connected:
- Schedule → Get Next Lead → Gmail → Notification

### 5.2 Test Connection
1. Click on the line between **"Get Next Lead"** and **"Gmail"**
2. You should see a **"Test step"** button
3. Click **"Test step"**
4. Should show: "Test successful"

---

## STEP 6: Activate the Workflow

### 6.1 Save Workflow
1. Click **"Save"** button (top-right)
2. Name it: `Hospital Email Outreach`

### 6.2 Activate
1. Look for **toggle switch** near "Save"
2. Click to turn **ON/green**
3. You'll see: "Workflow activated"

### 6.3 Verify
1. Wait 1 minute
2. Check your Gmail **Sent** folder
3. You should see first email sent to Yashoda Hospitals!

---

## STEP 7: Monitor Results

### 7.1 View Executions
1. Click **"Executions"** in left menu
2. You'll see list of runs
3. Green = success, Red = failed

### 7.2 Check Logs
1. Click on any execution
2. See which email was sent
3. See any errors

### 7.3 Manual Test
1. Click **"Test Workflow"** button (not "Activate")
2. This runs it once immediately
3. Check if email is sent

---

## ⚠️ IMPORTANT SETTINGS

### Gmail Sending Limits
| Day | Max Emails |
|-----|------------|
| 1-2 | 50 |
| 3-7 | 100 |
| 7+ | 200 |

### Start Slow
- Workflow set to **1 email per day**
- This is SAFE for Gmail
- After 2 weeks, you can increase

---

## 🔧 Troubleshooting

### Error: "Authentication failed"
**Fix:** Reconnect Gmail credential
1. Settings → Credentials
2. Delete "Gmail - Hospital Outreach"
3. Create new Gmail credential

### Error: "Too many emails"
**Fix:** n8n is trying to send more than Gmail allows
1. Check workflow is set to 1 per day
2. Check Gmail sent folder - you may have already sent to this person

### No emails being sent
**Fix:**
1. Check workflow is ACTIVE (toggle is green)
2. Check Executions for errors
3. Test manually with "Test Workflow"

### Want to start over with first hospital
**Fix:**
1. Go to Variables (in settings)
2. Find `leadIndex`
3. Set value to `0`

---

## 📱 What Happens Automatically

| Time | Action |
|------|--------|
| Day 1, 9 AM | Email sent to Yashoda |
| Day 2, 9 AM | Email sent to Kokilaben |
| Day 3, 9 AM | Email sent to Medanta |
| ... | ... |
| Day 15, 9 AM | Email sent to Paras |
| Day 16 | Reset → Email sent to Yashoda |

---

## 🎯 SUCCESS!

Once set up, you don't need to do anything!

- ✅ 1 email sent daily at 9 AM
- ✅ All 15 hospitals on rotation
- ✅ Automatic restart after all done
- ✅ Notifications when sent

---

## 📞 Need Help?

If stuck, send me screenshot of:
1. n8n dashboard
2. The error message

I'll help you fix it! 🚀
