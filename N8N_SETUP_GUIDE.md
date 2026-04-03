# n8n Cloud Setup Guide - Hospital Email Outreach Automation

## 📋 Prerequisites

1. **n8n Cloud Account** - Sign up at https://n8n.io/cloud
2. **Gmail Account** - For sending emails (or use any SMTP)
3. **Slack/Discord** - For notifications (optional)

---

## 🚀 Step 1: Set Up n8n Cloud

1. Go to **https://n8n.io/cloud**
2. Sign up with GitHub or Email
3. Create new **Workspace**
4. Click **Create Workflow**

---

## 📧 Step 2: Connect Gmail

1. Go to **Settings** → **Credentials**
2. Click **New Credential**
3. Select **Gmail OAuth2**
4. Click **Sign in with Google**
5. Authorize n8n to send emails
6. Name it: `Gmail - Hospital Outreach`

---

## 🔧 Step 3: Create the Workflow

### Workflow 1: Daily Email Sender (1 email/day)

**Nodes needed:**
1. **Schedule Trigger** - Runs once every 24 hours
2. **Code Node** - Gets next lead from list
3. **Gmail Node** - Sends email
4. **Slack/Discord** - Sends notification

**Detailed Setup:**

#### Node 1: Schedule Trigger
- Interval: Every 1 Day (at 9:00 AM)

#### Node 2: Code (Get Lead)
```javascript
// Hospital Leads Database
const leads = [
  {name: "Yashoda Hospitals", email: "query@yashodamail.com", city: "Hyderabad"},
  {name: "Kokilaben Hospital", email: "info@kdahmails.com", city: "Mumbai"},
  {name: "Medanta", email: "contactus@medanta.org", city: "Gurugram"},
  {name: "Max Healthcare", email: "wecare@maxhealthcare.com", city: "Delhi"},
  {name: "Apollo Hospitals", email: "info@apollohospitals.com", city: "Chennai"},
  {name: "MIOT International", email: "info@miotinternational.com", city: "Chennai"},
  {name: "Manipal Hospital", email: "info@manipalhospitals.com", city: "Bangalore"},
  {name: "Narayana Health", email: "info@narayanahealth.org", city: "Bangalore"},
  {name: "Fortis Hospitals", email: "reachus@fortishealthcare.com", city: "Multiple"},
  {name: "Aster Hospitals", email: "india.corporateoffice@asterdmhealthcare.com", city: "Multiple"},
  {name: "HCG Cancer", email: "info@hcgoncology.com", city: "Bangalore"},
  {name: "Sterling Hospital", email: "info@sterlinghospitals.com", city: "Ahmedabad"},
  {name: "Marengo CIMS", email: "info@cims.org", city: "Ahmedabad"},
  {name: "Artemis Hospital", email: "enquiry@artemishospitals.com", city: "Gurugram"},
  {name: "Paras Hospital", email: "contact.patna@parashospitals.com", city: "Patna"}
];

// Get current index (stored in workflow variables)
const currentIndex = $vars.leadIndex || 0;
const currentLead = leads[currentIndex];

if (!currentLead) {
  // Reset if all done
  $vars.leadIndex = 0;
  return [{json: {done: true, message: "All leads contacted!"}}];
}

return [{json: {...currentLead, index: currentIndex}}];
```

#### Node 3: Gmail Send
- To: `{{ $json.email }}`
- Subject:
```
🤖 Free AI Voice Agent Demo for {{ $json.name }} - {{ $json.city }}
```
- Body (HTML):
```html
<h2>Dear Sir/Madam,</h2>

<p>I hope this email finds you well.</p>

<p>I'm <strong>Dr. Gajanan M. Sonwane, PhD</strong>, a pharmaceutical research scientist with expertise in AI automation. I recently built an <strong>AI Voice Agent</strong> demonstration for Yashoda Hospitals Hyderabad to showcase how AI can transform patient engagement.</p>

<p><strong>🎯 Live Demo:</strong> https://gajanan8055.github.io/yashoda-voice-agent/</p>

<h3>What It Offers:</h3>
<ul>
<li>🎤 <strong>Voice interaction</strong> - Patients speak or type (no app needed)</li>
<li>📅 <strong>Appointment booking</strong> - Intelligent scheduling assistance</li>
<li>👨‍⚕️ <strong>Doctor matching</strong> - Find right specialists instantly</li>
<li>🌐 <strong>3 languages</strong> - English, Telugu, Hindi support</li>
<li>🚑 <strong>Emergency routing</strong> - Critical cases directed immediately</li>
<li>💊 <strong>Health packages</strong> - Information on checkups & services</li>
</ul>

<h3>Key Benefits:</h3>
<ul>
<li>✅ 24/7 availability (even at 3 AM)</li>
<li>✅ Reduces phone call volume by 60%</li>
<li>✅ Works on mobile, tablet, desktop</li>
<li>✅ No app download required</li>
<li>✅ Multi-language support for diverse patients</li>
</ul>

<h3>Pricing:</h3>
<ul>
<li>Pilot (1 month): ₹15,000</li>
<li>Annual Standard: ₹25,000/month</li>
<li>Enterprise: Custom quote</li>
</ul>

<p>I'd love to schedule a <strong>15-minute demo</strong> at your convenience.</p>

<p><strong>Contact:</strong><br>
📱 +91 8055032265<br>
📧 gajanansonwane63@gmail.com</p>

<p>Best regards,<br>
<strong>Dr. Gajanan M. Sonwane, PhD</strong><br>
Research Scientist | AI Automation Expert</p>

<hr>
<p><em>This is a personalized outreach email. If you'd like to unsubscribe or prefer different contact methods, please let me know.</em></p>
```

#### Node 4: Increment Index (Code)
```javascript
// Increment lead index for next run
$vars.leadIndex = $input.first().json.index + 1;
return [{json: {index: $vars.leadIndex}}];
```

#### Node 5: Discord/Slack Notification (Optional)
- Send message to your channel with lead info

---

## ⏰ Step 4: Activate Workflow

1. Click **Activate** toggle (top right)
2. Set it to run daily at 9 AM
3. n8n Cloud will run it automatically!

---

## 📊 Step 5: Track Results

Create a Google Sheet with columns:
- Hospital Name
- Email
- City
- Status (Sent/Pending/Responded)
- Response Date
- Notes

Update via n8n Google Sheets node!

---

## 🔄 Workflow 2: Follow-up Sequence (3 Days Later)

**Trigger:** Schedule (Every 3 days)

**Logic:**
1. Check which leads didn't respond
2. Send follow-up email:
```
Subject: Following up: AI Voice Agent Demo for {{ $json.name }}
```

---

## 🎯 Expected Results

| Timeline | Leads Contacted | Responses (est.) | Clients (est.) |
|----------|-----------------|------------------|----------------|
| Week 1 | 7 | 2-3 | 0-1 |
| Week 2 | 14 | 4-6 | 1-2 |
| Week 3 | 15 | 6-8 | 2-3 |
| Week 4 | 15 (follow-up) | 8-10 | 3-5 |

**Revenue: 3-5 clients × ₹25,000 = ₹75,000 - ₹1,25,000/month**

---

## ⚠️ Important Notes

1. **Warm up Gmail** - Start with 1 email/day, increase after 2 weeks
2. **Check spam** - First emails may go to spam
3. **Reply manually** - n8n only SENDS, you reply
4. **n8n Cloud limits** - Free tier: 100 workflow runs/month

---

## 📞 Need Help?

If you get stuck setting up n8n, share your workflow screenshots and I'll guide you through!

---

**Next Steps:**
1. Sign up for n8n Cloud
2. Import the JSON file I created
3. Connect Gmail
4. Activate!

Good luck with the outreach! 🚀
