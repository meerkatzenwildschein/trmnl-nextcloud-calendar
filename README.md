# trmnl-nextcloud-calendar

A **trmnl-Receipt** configuration to display your upcoming events from a Nextcloud Calendar on your TRMNL dashboard.

This receipt utilizes Nextcloud's API to fetch dashboard widget data, specifically the calendar events.

![Nextcloud Calendar Preview](preview.png)

## 🚀 Setup

### Prerequisites
An active Nextcloud instance with the **Calendar** app enabled.

### 1\. Configuration File (`settings.yml`)

Copy the provided `settings.yml` into your TRMNL configuration and adjust the following parameters:

```yaml
---
strategy: polling
no_screen_padding: 'no'
dark_mode: 'no'
static_data: ''
polling_verb: get
polling_url: https://{{domain}}/ocs/v2.php/apps/dashboard/api/v2/widget-items?widgets%5B%5D=calendar
polling_headers: 'Authorization=Basic XXXXXXXXXXXXXX=&Accept=application/json&OCS-APIRequest=true'
name: Nextcloud Calendar
refresh_interval: 720
```

#### Configuration Steps:

1.  **Update the Domain:** Replace `{{domain}}` in the `polling_url` with the actual domain of your Nextcloud instance (e.g., `https://cloud.mydomain.com`).
2.  **Update the Authorization Header:** Replace `XXXXXXXXXXXXXX` in `polling_headers` with the **Base64-encoded credential string** generated from your Nextcloud App Password. Follow the detailed steps below.

-----

## 🔐 Creating and Using the Nextcloud App Password

For security reasons, you should use an **App Password** instead of your main account password to authorize the TRMNL receipt to access your calendar data.

### Step A: Generate the App Password in Nextcloud

1.  Log in to your Nextcloud instance.

2.  Click on your **Profile Picture** (top right corner) and select **Settings**.

3.  Navigate to **Security** (or **App passwords**) in the left sidebar.

4.  In the "App passwords" section, enter a descriptive name for the device (e.g., `TRMNL-Dashboard`) and click **Create new App password**.

5.  Nextcloud will display your **username** and the **newly generated App password** (which is a long, random string). **Save these immediately**, as they will not be displayed again.

    > ⚠️ **Important:** Your TRMNL App Password consists of the username and the App Password string, combined with a colon (`:`).

    > **Example Credential String:** `your_username:the_app_password_string`

### Step B: Encoding the Credentials for the `settings.yml`

The TRMNL receipt requires the authorization credentials to be [Base64-encoded](https://en.wikipedia.org/wiki/Base64) to be used in the `Authorization: Basic` header.

Use your terminal to generate the required string:

1.  **Open your terminal.**

2.  **Execute the following command**, replacing the example string with your actual credentials (`your_username:the_app_password_string`):

    ```bash
    echo -n "your_username:the_app_password_string" | base64
    ```

3.  The output will be your **Base64-encoded string**.

    **Example Output:** `YWRtaW46c2VjcmV0MTIzNDU=`

### Step C: Update the `polling_headers`

Take the **Base64-encoded string** from Step B and replace `XXXXXXXXXXXXXX` in your `settings.yml` file.

**Before (Example):**
`polling_headers: 'Authorization=Basic XXXXXXXXXXXXXX=&Accept=application/json&OCS-APIRequest=true'`

**After (Example):**
`polling_headers: 'Authorization=Basic YWRtaW46c2VjcmV0MTIzNDU=&Accept=application/json&OCS-APIRequest=true'`

