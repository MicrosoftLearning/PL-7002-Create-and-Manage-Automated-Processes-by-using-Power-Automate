---
lab:
  title: 'Lab 5: Button flow'
  module: 'Module 4: Build flows to manage user information'
  description: In this lab you will create a button flow.
  duration: 15 minutes
  level: 100
  islab: true
---

# Practice Lab 5 – Button flow

In this lab you will create a button flow.

## What you will learn

- How to create a Power Automate instant button flow

## High-level lab steps

- Create a button flow
- Use trigger tokens
- Add user input
- Test the flow
  
## Prerequisites

- Must have completed **Lab 2: Data model**

## Detailed steps

## Exercise 1 – Create button flow

### Task 1.1 - Create the trigger

1. Navigate to the Power Automate portal `https://make.powerautomate.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. Select **+ Create** from the left-side menu.

1. Select **Instant cloud flow**.

1. Enter `Create opportunity` for **Flow name**.

1. Select **Manually trigger a flow**.

1. Select **Create**.

### Task 1.2 - Add user input

1. Select the **Manually trigger a flow** trigger.

1. Select **+ Add an input**.

1. Select **Text**.

1. Enter `Customer Name` for **Input**.

1. Enter `Please enter the customer name` for **Please enter your input**.

1. Select **+ Add an input**.

1. Select **Text**

1. Enter `Comments` for **Input**.

1. Enter `Any comments` for **Please enter your input**.

1. Select **+ Add an input**.

1. Select **Number**

1. Enter `Potential Sale` for **Number**.

    ![Screenshot of user input.](../media/user-input.png)

### Task 1.3 - Add create opportunity action

1. Select the **+** icon below the **Manually trigger a flow** trigger to add an action.

1. Enter `add row` in the search box.

1. Select **Add a new row** under **Microsoft Dataverse**.

1. Enter `Dataverse` for **Connection name**.

1. Make sure **Oauth** is selected for **Authentication type**.

1. Select **Sign in**.

1. Use your tenant credentials.

1. Select the **Add a new row** action name and enter `New opportunity`.

1. Select **Opportunities** for **Table Name**.

1. Enter `/` into the **Customer** field and select **Insert dynamic content**, select **See more**.

1. Select **Customer Name**.

1. Select the **Opportunity Subject** field and enter `New opportunity`

1. Select the **Owner Name** field and enter `MOD Administrator`

1. Select **Show all**.

1. Enter `/` into the **Amount** field and select **Insert dynamic content**.

1. Select **Potential Sale**.

1. Enter `/` into the **Estimated Close Date** field and select **Insert expression**.

1. Enter the expression `utcNow()` and select **Add**.

    ![Screenshot of new opportunity action.](../media/new-opportunity-action.png)

1. Select the **Notes** field, select the Dynamic content icon, and then select **See more**.

1. Select **Comments**.

1. Select **Save**.

## Exercise 2 – Test button flow

### Task 2.1 - Run button flow

1. Select **Test**

1. Select **Manually**.

1. Select **Test**.

    ![Screenshot of testing button flow.](../media/user-input-test.png)

1. Enter the following details:

   1. Customer Name=`Button test`
   1. Comments=`This is a test`
   1. Potential Sale=`9999`

1. Select **Run flow**.

1. Select **Done**.

1. Select the **<-** Back button from the top left of the command bar.

### Task 2.2 - Verify opportunity record created

1. Navigate to the Power Apps Maker portal `https://make.powerapps.com`

1. Make sure you are in the **lab environment** you selected in Lab 0.

1. In the left navigation pane, select **Tables**.

1. Select **Opportunity**.

1. Verify that a **new opportunity record** was created.
