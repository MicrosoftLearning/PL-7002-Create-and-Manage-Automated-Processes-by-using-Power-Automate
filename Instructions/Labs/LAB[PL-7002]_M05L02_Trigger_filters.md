---
lab:
  title: 'Lab 7: Trigger filters'
  module: 'Module 5: Power Automate’s deep integration across multiple data sources'
  description: In this lab you will filter on an update trigger.
  duration: 25 minutes
  level: 100
  islab: true
---

# Practice Lab 7 – Trigger filters

In this lab you will filter on an update trigger.

## What you will learn

- How to filter triggers

## High-level lab steps

- Create an automated flow
- Add column filter
- Add query filter

## Prerequisites

- Must have completed **Lab 2: Data model**

## Detailed steps

## Exercise 1 - Schema name

### Task 1.1 - Column schema name

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **Opportunity**.

1. Under **Schema**, select **Columns**.

1. Select the **Opportunity Status** column.

    ![Screenshot of status columns.](../media/opportunity-status-column.png)

1. Expand **Advanced options**.

    ![Screenshot of column schema name.](../media/column-schema-name.png)

1. Copy the **Logical name** for use in the flow.

> [!NOTE]
> The prefix for your Opportunity Status column may be different.

## Exercise 2 – Create automated flow

### Task 2.1 - Create the trigger

1. Navigate to the Power Automate portal `https://make.powerautomate.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. Select **+ Create** from the left navigation menu.

1. Select **Automated cloud flow**.

1. Enter `Opportunity Closed` for **Flow name**.

1. Enter `Dataverse` in search all triggers.

1. Select **When a row is added, modified, or deleted**.

1. Select **Create**.

### Task 2.2 - Configure the trigger

1. Select the **When a row is added, modified, or deleted** trigger.

1. Select the **When a row is added, modified, or deleted** trigger name and enter `Opportunity changed`.

> [!NOTE]
> If you encounter an issue editing the trigger name, use **Copilot** to rename it.  
> Select **Copilot**, and in the Copilot chat enter the following prompt:
> `Rename the trigger to Opportunity changed`.

3. Select **Modified** for **Change Type**.

1. Select **Opportunities** for **Table Name**.

1. Select **Organization** for **Scope**.

    ![Screenshot of update row trigger.](../media/update-trigger.png)

### Task 2.3 - Send email

1. Select the **+** icon under the **Opportunity changed** trigger to add an action.

1. Enter `email` in the search box.

1. Select **Send an email (V2)** under **Office 365 Outlook**.

1. Select **Send an email (V2)** action name and enter `Notify by email`

1. Select the **To** field and enter `MOD Administrator`.

1. Select your tenant user email for **To**.

1. Select the **Subject** field and enter `Opportunity closed`

1. Select the **Body** field and select the **Dynamic content** icon.

1. Select **Opportunity Subject** from **Opportunity changed**.

1. Select the **Body** field, select the **Dynamic content** icon, and then select **See more**.

1. Select **Opportunity Status** from **Opportunity changed**.

### Task 2.4 - Column filter

1. Select the **Opportunity changed** trigger step.

1. Select the **Select Columns** field and enter the **Logical name** from the previous exercise, for example: `cr977_opportunitystatus`

> [!NOTE]
> The prefix for your status column will be different.

### Task 2.5 - Row filter

1. Select the **Opportunity changed** trigger.

1. Select the **Filter Rows** field and enter `cr977_opportunitystatus eq 3` using the **Logical name** from the previous exercise.

    ![Screenshot of trigger filter.](../media/trigger-filter.png)

> [!NOTE]
> The prefix for your status column will be different.

3. Select **Save**.

## Exercise 3 – Test the automated flow

### Task 3.1 - Run the automated flow manually

1. Select **Test**

1. Select **Manually**.

1. Select **Test**.

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com` in a new browser tab.

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **Opportunity**.

1. Under **Opportunity columns and data**, choose any record and change the **Opportunity status** to **Closed**.

1. In the Power Apps Maker portal, select the **App launcher** in the top left of the browser window and then select **Outlook**.

1. Verify that an email notification with the subject **Opportunity closed** was received.