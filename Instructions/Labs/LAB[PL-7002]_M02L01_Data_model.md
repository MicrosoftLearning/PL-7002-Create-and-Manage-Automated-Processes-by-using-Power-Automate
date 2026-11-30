---
lab:
  title: 'Lab 2: Data model'
  module: 'Module 2: Get started with Microsoft Dataverse'
  description: In this lab you will create Dataverse tables and columns.
  duration: 40 minutes
  level: 100
  islab: true
---

# Practice Lab 2 – Data model

In this lab you will create Dataverse tables and columns.

## What you will learn

- How to create tables and columns in Microsoft Dataverse
- How to create a relationship with a lookup column

## High-level lab steps

- Create a custom table
- Add columns to the table
- Create relationship to the by using a lookup column
  
## Prerequisites

- Must have completed **Lab 0: Validate lab environment**

## Detailed steps

## Exercise 1 – Create custom tables

### Task 1.1 - Create the Opportunity table

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **+ New table**, and select **Table (advanced properties)**.

    ![Screenshot of creating a new table in Dataverse.](../media/create-new-table-dataverse.png)

1. Enter `Opportunity` for **Display name**.

### Task 1.2 - Primary column

1. Select **Primary column** tab next to **Properties** tab.

    ![Screenshot of primary column.](../media/primary-column.png)

1. Enter `Opportunity Subject` for **Display name**.

1. Select **Save**.

### Task 1.3 - Add columns

1. In the **Opportunity columns and data** section, select **+** to add a new column.

    ![Screenshot of data pane.](../media/data-pane.png)

1. In the **New column** pane, enter and select the following values:

   1. Display name: `Owner Name`
   1. Data type: **Single line of text**
   1. Required: **Business required**

    ![Screenshot of new column pane.](../media/new-column-pane.png)

1. Select **Save**.

1. In the **Opportunity columns and data** section, select **+** to add a new column.

1. In the **New column** pane, enter and select the following values:

   1. Display name: `Customer`
   1. Data type: **Single line of text**
   1. Required: **Business required**

1. Select **Save**.

1. In the **Opportunity columns and data** section, select **+** to add a new column.

1. In the **New column** pane, enter and select the following values:

   1. Display name: `Address`
   1. Data type: **Single line of text**
   1. Required: **Optional**

1. Expand **Advanced options** and enter `200` for **Maximum character count**.

1. Select **Save**.

1. In the **Opportunity columns and data** section, select **+** and in the **New column** pane, enter and select the following values:

   1. Display name: `Estimated Close Date`
   1. Data type: **Date and time**
   1. Format: **Date only**
   1. Required: **Optional**

1. Select **Save**.

1. In the **Opportunity columns and data** section, select **+** and in the **New column** pane, enter and select the following values:

   1. Display name: `Amount`
   1. Data type: **Currency**
   1. Required: **Optional**

1. Select **Save**.

1. In the **Opportunity columns and data** section, select **+** and in the **New column** pane, enter and select the following values:

   1. Display name: `Notes`
   1. Data type: **Text** → **Multiple lines of text** → **Plain text**
   1. Format: **Text**
   1. Required: **Optional**

1. Select **Save**.

### Task 1.4 - Add choice column

1. In the **Opportunity columns and data** section, select **+** and in the **New column** pane, enter and select the following values:

   1. Display name: `Opportunity Status`
   1. Data type: **Choice** → **Choice**
   1. Required: **Optional**

1. Select **No** for **Sync with global choice?**

1. Enter `New` for **Label** and enter `1` for **Value**.

1. Select **+ New choice**, enter `Open` for **Label**, and then enter `2` for **Value**.

1. Select **+ New choice**, enter `Closed` for **Label**, and then enter `3` for **Value**.

1. Select **New** for **Default choice**.

    ![Screenshot of new choice column pane.](../media/new-local-choice.png)

1. Select **Save**.

## Exercise 2 – Create relationship

### Task 2.1 - Create a lookup column

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **Opportunity**.

1. In the **Opportunity columns and data** section, select **+** and in the **New column** pane, enter or select the following values:

   1. Display name: `Account`
   1. Data type: **Lookup** → **Lookup**
   1. Required: **Optional**
   1. Related table: **Account**

    ![Screenshot of new lookup column pane.](../media/new-lookup.png)

1. Select **Save**.

## Exercise 3 – Data

### Task 3.1 - Add opportunity records

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **Opportunity**.

1. In the **Opportunity columns and data** section, select the drop-down caret next to **Edit** and select **Edit in new tab**.

1. Select **+ New row** → **New row**, then enter and select the following values:

   1. Opportunity Subject: `100 Widgets`
   1. Owner Name: `MOD Administrator`
   1. Customer: `Adventure Works`
   1. Estimated Close Date: **Pick a date in the previous month**
   1. Amount: `10,000`
   1. Opportunity Status: **Closed**

1. Select **Insert row below**, then enter and select the following values:

   1. Opportunity Subject: `Key customer`
   1. Owner Name: `MOD Administrator`
   1. Customer: `Fabrikam`
   1. Estimated Close Date: **Pick a future date in the current month**
   1. Opportunity Status: **New**
   1. Amount: `50,000`

1. Select **Insert row below**, then enter and select the following values:

   1. Opportunity Subject: `New customer`
   1. Owner Name: `MOD Administrator`
   1. Customer: `Coho Winery`
   1. Estimated Close Date: **Pick a future date in the next month**
   1. Amount: `25,000`
   1. Opportunity Status: **New**

1. Select **Insert row below** then enter and select the following values:

   1. Opportunity Subject: `Repeat customer`
   1. Owner Name: `MOD Administrator`
   1. Customer: `Fourth Coffee`
   1. Estimated Close Date: **Pick a future date in the next month**
   1. Amount: `15,000`
   1. Opportunity Status: **Open**

    ![Screenshot of edit data pane.](../media/edit-data.png)

1. Close the tab.
