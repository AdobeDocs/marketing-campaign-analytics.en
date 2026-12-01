---
title: Models Overview
description: Learn how to build, train, score, and manage machine learning models in Marketing Campaign Analytics to measure and predict marketing outcomes.
feature: Models
exl-id: c43d9bc9-4429-45c2-9247-bd24510a24be
autotag-review: '2026-05-01T08:59:10.903Z'
TQID: 'https://experienceleague.adobe.com/T37YTKQlT1mUIfGkJwQkLLGkP0WfTs6jUbZpskPUHgo'
product_v2:
  - id: b88c80e3-31df-4609-989d-d4dac0e6d973
    internal-label: Marketing Campaign Analytics
feature_v2:
  - id: a234aebd-3855-4376-a64d-29b38411e0c5
    internal-label: Marketing mix modeling
  - id: a567f0f7-0057-4079-8ded-5b24cc25af15
    internal-label: Harmonized data
  - id: f40f1683-8300-4054-aab8-77da06ad63ff
    internal-label: Models
  - id: fe1c9ae8-a908-4ae1-a0b6-fcf35177b134
    internal-label: Marketing touch attribution
subfeature_v2:
  - id: a9505d76-24a1-4ffe-bd01-6ac32d5af453
    internal-label: Model insights
  - id: c89e26b6-808d-4500-8b01-450a63466999
    internal-label: Build model
  - id: cb40363e-1205-4921-971c-9ee6bdb18329
    internal-label: Scoring data
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# Models overview

{{mm-mca-rebranding}}

The model functionality in Marketing Campaign Analytics allows you to configure, train, and score models specific to your business objectives. The training and scoring supports AI-driven transfer learning between multitouch attribution and marketing mix modeling.

The models are based on the harmonized data that you create as part of the application workflow.

A model in Marketing Campaign Analytics is a machine learning model employed to measure and predict a specified outcome based on marketing investments. Marketing touchpoints and summary-level data can be used as an input. Marketing Campaign Analytics allows you to create variants of models based on different sets of variables, dimensions, and outcomes, such as revenues, units sold, leads.

A model requires:

* One conversion.
* One or more marketing touchpoints (channels) comprised of summary-level data, marketing touchpoint data (event data) or both.
* A configurable lookback window.
* A configurable training window.

A model can optionally include:

* External factors.
* Internal factors.
* Prior knowledge of marketing contributions from other sources such as past stakeholder experience, incremental testing, other models.
* Spend share, which uses relative spend share as a proxy when marketing data is sparse.

When a model is first created, the creation immediately kicks off the training and scoring process. After the completion of the initial training and scoring run, model insights are available for review. A model is subsequently retrained. Also, when data is added to the model, a manual rescore of the model is required. Retraining and rescoring are an iterative process as new findings and information emerge and adjustments are needed to obtain a model fit that is most appropriate for your business objectives.

## Full funnel modeling

{{release-limited-testing-section}}

Full funnel modeling lets you model the real stages of their funnel. For example, from newsletter sign-up up to a purchase. Full funnel modeling shows how marketing moves customers through that funnel. Full funnel modeling gives upper-funnel channels credit for the conversions these channels influence downstream, and reconciles the results so contributions add up correctly with no double-counting.

You use full funnel modeling to model on one upper funnel KPI alongside one lower funnel KPI. 

* Examples of upper funnel KPIs are newsletter signups and other brand awareness metrics.
* Examples of lower funnel metrics are typical conversion metrics, such as revenue and orders. 

Upper funnel tactics often get lesser credit in a conversion focused MMM model. Full funnel modeling  helps you to understand:

* Which media and marketing tactics contributed to the upper funnel goal.
* Which media and marketing tactics drove indirect impact on the conversion goal. The upper funnel model weights are an input to the lower funnel model to give higher weight to the media and marketing tactics where relevant. 

You configure full funnel modeling when you [build a model](#build-models).

## Build models

To build a model, use the Marketing Campaign Analytics step-by-step guided model configuration flow available when you select **[!UICONTROL Open model canvas]**. See [Build models](build.md) for more details.

## Manage models

To view a table of your current models, in the Marketing Campaign Analytics interface:

1. Select ![FileDataS2](/help/assets/icons2/FileData.svg) **[!UICONTROL Models]** from the left rail.
   
1. You see a table of the current models.

   The table columns specify details about the model.

   | Column name | Details |
   |---|---|
   | **[!UICONTROL Name]** | Name of the model. If a model is enabled for full funnel modeling, you see a [!BADGE Full funnel]{type=Informative} bage.|
   | **[!UICONTROL Description]** | Description of the model. |
   | **[!UICONTROL Conversion event]** | The conversion you have selected for the model. |
   | **[!UICONTROL Run frequency]** | The running frequency of training the model. |
   | **[!UICONTROL Last run]** | The date and time of the last training of the model. |
   | **[!UICONTROL Status]** | The status of the model. |

   To sort the table on any column in ascending ![ArrowMoveUpS2](/help/assets/icons2/ArrowMoveUp.svg) or descending ![ArrowMoveDownS2](/help/assets/icons2/ArrowMoveDown.svg) order, select the title of the column. 

   To sort or resize the **[!UICONTROL Name]** column, select **[!UICONTROL Name]** ![ChevronDown](/help/assets/icons/ChevronDown.svg). From the context menu select **[!UICONTROL Sort ascending]**, **[!UICONTROL Sort descending]**, or **[!UICONTROL Resize column]**. To resize the **[!UICONTROL Name]** column, hover over the column separator.

   The reported status of the model is dependent on where a model is within its lifecycle. For example, whether a model is created, (re-)trained successfully or not, or (re-)scored successfully or not. 
   
   In the table below:

   * ![Checkmark](/help/assets/icons/Checkmark.svg) - indicates a successful execution of a step in the model lifecycle.
   * ![Clock](/help/assets/icons/Clock.svg) - indicates a current ongoing execution of a step in the model lifecycle.
   * ![Close](/help/assets/icons/Close.svg) - indicates a failed execution of a step in the model lifecycle.
  
   | Status | [Build](/help/models/build.md) | [Train](/help/models/train-score.md#train) | [Score](/help/models/train-score.md#score) | [Retrain](/help/models/train-score.md#train) | [Rescore](/help/models/train-score.md#score) |
   |---|:---:|:---:|:---:|:---:|:---:|
   | In progress | ![Checkmark](/help/assets/icons/Checkmark.svg) | | | | |
   | In progress | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Clock](/help/assets/icons/Clock.svg) | | | |
   | In progress | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Clock](/help/assets/icons/Clock.svg) | | |
   | In progress | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Clock](/help/assets/icons/Clock.svg) | |
   | In progress | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) |  ![Clock](/help/assets/icons/Clock.svg) |
   | Training failed | ![Checkmark](/help/assets/icons/Checkmark.svg)  | ![Close](/help/assets/icons/Close.svg) | | | |
   | Training failed | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Close](/help/assets/icons/Close.svg) | |
   | Training successful | ![Checkmark](/help/assets/icons/Checkmark.svg)  | ![Checkmark](/help/assets/icons/Checkmark.svg) | | | |
   | Training successful | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | |
   | Scoring failed | ![Checkmark](/help/assets/icons/Checkmark.svg)  | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Close](/help/assets/icons/Close.svg) | | |
   | Scoring failed | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Close](/help/assets/icons/Close.svg)|
   | Scoring successful | ![Checkmark](/help/assets/icons/Checkmark.svg)  | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | | |
   | Scoring successful | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg) | ![Checkmark](/help/assets/icons/Checkmark.svg)|

   {style="table-layout:fixed"}

1. To change the columns displayed for the list, select ![Column settings](/help/assets/icons/ColumnSetting.svg) and toggle columns on ![Check](/help/assets/icons/Checkmark.svg) or off.

You can take the following actions on a specific model.

### Model insights

The model insights functionality is only available on successfully trained and scored models.

To view the insights of a model:

1. Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]** from the left rail.
1. Select the model name. 

You are redirected to [Model Insights](insights.md).  

### View details

To view more details of a model:

1. Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]** from the left rail.
   
1. Select ![Info](/help/assets/icons/Info.svg) for a model to show a pop-up with details like **[!UICONTROL Description]**, **[!UICONTROL Run frequency]**, **[!UICONTROL Last run status]**, **[!UICONTROL Spend share]**, and more.

   


### Duplicate

You can quickly duplicate a model.

1. Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]** from the left rail.

1. Select ![More](/help/assets/icons/More.svg) for a model, and from the context menu select **[!UICONTROL Duplicate]**.

You are redirected to the steps to create a new model, with a proposed name composed of the original model's name appended with **[!UICONTROL (Copy)] (_n_)**.

### Edit

You can edit the name, description and the scheduling of training and scoring of a model.

1. Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]** from the left rail.

1. Select ![More](/help/assets/icons/More.svg) for a model, and from the context menu select **[!UICONTROL Edit]**.

   In the **[!UICONTROL Edit model]** dialog:

   ![Edit a model](../assets/model-edit.png)

   * Enter a new **[!UICONTROL Name]** and **[!UICONTROL Description]**.

   * To enable scheduling, enable **[!UICONTROL Enable schedule model training and scoring]**. You can only enable scheduling for models that are trained and scored.

      1. Select a **[!UICONTROL Scoring frequency]**:

         * **[!UICONTROL Daily]**: Enter a valid time (for example `10:00 am`) or use ![Clock](/help/assets/icons/Clock.svg) to define the time.
         * **[!UICONTROL Weekly]**: Select a day of the week and enter a valid time (for example `10:00 am`) or use ![Clock](/help/assets/icons/Clock.svg) to define the time.
         * **[!UICONTROL Monthly]**: Select a day of the month from the Run on every drop-down menu and enter a valid time (for example `10:00 am`) or use ![Clock](/help/assets/icons/Clock.svg) to define the time.

      1. Select a **[!UICONTROL Training frequency]** from the drop-down menu: **[!UICONTROL Monthly]**, **[!UICONTROL Quarterly]**, **[!UICONTROL Yearly]**, or **[!UICONTROL None]**. 

   * If full funnel model is enabled, the option **[!UICONTROL Enable full funnel attribution]** is disabled. You can not turn off full funnel modeling once the option is enabled on a model.

   * To [make score data available to Customer Journey Analytics](build.md#customer-journey-analytics), select **[!UICONTROL Enable scores for Customer Journey Analytics]**.

     Once scores are enabled for Customer Journey Analytics you are unable to disable this setting unless the model is deleted.

   * To update the [granular insights reporting fields](/help/models/build.md#granular-insights-reporting-fields), in the **[!UICONTROL Granular Insights Reporting Fields]** section:
     1. Select one or more harmonized fields from the **[!UICONTROL _Select harmonized fields_]** underneath **[!UICONTROL Includes]**. The selected harmonized fields are added to the panel.
     1. Select **[!UICONTROL *Harmonized field*]** ![CrossSize100](/help/assets/icons/CrossSize100.svg)  to remove a harmonized field from the container with the selected harmonized fields.
     1. Select **[!UICONTROL Clear all]** to remove all selected harmonized fields.

      >[!IMPORTANT]
      >Any model with MTA that is created before January 12, 2026 should be duplicated to enable granular model insights.<br/>
      >Rescoring is required for any existing model to reflect the updated granular dimensions in the score data.
      >

1. Select **[!UICONTROL Save]**.

### Train

Retrain a model when you want to include new incremental marketing and factor data. See [Train and score models](train-score.md#train) for more information.

### Score

You can incrementally score a model based on new marketing data or rescore a model for a specific date range. See [Train and score models](train-score.md#score) for more information.

### Delete models

To delete a model:

1. Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]** from the left rail.
1. Select ![More](/help/assets/icons/More.svg) for a model, and from the context menu select **[!UICONTROL Delete]**. Alternatively, select ![Delete](/help/assets/icons/Delete.svg) **[!UICONTROL Delete]** from the blue action bar.
1. Select **[!UICONTROL Delete]** in the **[!UICONTROL Delete model]** confirmation dialog to delete the model. Select **[!UICONTROL Cancel]** to cancel.

To delete multiple models:

1. Select multiple models.
1. From the blue action bar, select ![Delete](/help/assets/icons/Delete.svg) **[!UICONTROL Delete]** to delete the models. 
1. Select **[!UICONTROL Delete]** in the **[!UICONTROL Delete *x* models]** confirmation dialog to delete the models. Select **[!UICONTROL Cancel]** to cancel.

