# Provide Data to OXFORDIA

This page is for **data administrators**: the people who decide what data lives on an OXFORDIA Node and who may compute what against it.

Data administrators work in the node's web dashboard, signed in with a WebID from their institution's identity provider. If you don't have one yet, see [Create accounts and client credentials](deploy.md#create-accounts-and-client-credentials).

---

## 1. Sign in to the dashboard

Open your institution's OXFORDIA Node in a browser and sign in with your identity provider account.

The dashboard lists the datasets currently on the node.

![The OXFORDIA data dashboard showing two datasets with Copy data url, View Admin Access, and View Researcher Access actions](assets/images/dataupload-dashboard.png)

---

## 2. Upload a dataset

Click **+ Create** and choose the upload form for your data:

| Upload form | Use it for |
|---|---|
| **Nemaline Pilot CSV Upload** | The Nemaline Myopathy Data Federation pilot template (V1.0, 13 Oct 2026) |
| **Legacy Nemaline CSV Upload** | Datasets in the original nemaline format |
| **Angelman CSV Upload** | Angelman syndrome quality-of-life assessments |

Each form expects a CSV in its plugin's format; see [Data Plugins](plugins/data-plugins.md) for the columns.

For the **nemaline pilot**, fill in the *Pilot Run NM Data fed XLSX file for pod upload V1.0* template and save it as a plain CSV. Columns are read by position, so do not add, remove or reorder them. The template has no participant ID column; participants are identified only by row number.

On upload the CSV is converted to RDF and stored in the node's triplestore. The importer also:

- computes derived fields (for the nemaline pilot: height and weight Z-scores, functional status, and the ambulation Kaplan–Meier inputs), so that every site derives them identically
- skips blank rows, and skips and reports any values it does not recognise
- creates a default Statistic Access Rule for the dataset (see step 4)

The dataset then appears in the dashboard and opens in the plugin's table view.

![Nemaline Myopathy Assessments data table showing participant records](assets/images/dataupload-nemaline-data.png)

---

## 3. Share raw data with colleagues at your site

To let other administrators at your institution manage a dataset, use **Resource Sharing**.

Open the dataset, click **Views**, and open the Resource Sharing dialog. Add colleagues by WebID and choose their access level (Viewer, Editor, and so on).

![Resource Sharing Preferences dialog showing Public Access, Authenticated Agents, and Individual Agents fields with WebID entry](assets/images/dataupload-admin-access.png)

!!! warning "Resource Sharing vs. Statistic Access Rules"
    Resource Sharing grants access to the **raw data**. Use it only for colleagues at your own site who need to manage the dataset. To let external researchers *compute against* the data without seeing individual records, use Statistic Access Rules instead.

---

## 4. Review the Statistic Access Rule

The most important configuration on an OXFORDIA Node is the **Statistic Access Rule (SAR)**. This is where your institution makes its policy choices: which researchers may compute which statistics, on which fields, broken down by which variables, and under what thresholds.

Open a dataset and click **Edit Statistic Access Rule**.

### The default rule

Every uploaded dataset starts with a default rule written by its Data Plugin. For a nemaline pilot dataset, it follows the pilot guidance (minimum count 3, the UK default):

- **Count** of participants, broken down by any one or two categorical fields
- **Mean** and **Standard deviation** of every numeric field, by causative gene, gender, zygosity or functional status
- **Kaplan–Meier** of age at attaining ambulation, by the same variables

!!! warning "Check the allowed agents"
    The default rule comes with a pre-filled allowed agent. Before sharing the dataset URL, replace it with the WebIDs of the researchers your institution has approved, and tighten or remove any statistics and fields your institution's policy does not permit.

### What a rule contains

| Part | Description |
|---|---|
| **Allowed Agents** | WebIDs of the researchers who may query this dataset |
| **Statistic policies** | One section per statistic (`count`, `mean`, `standard-deviation`, `kaplan-meier`) |
| **Allowed paths** | Within each statistic, the fields (graph paths) it may run on |
| **Group-by paths** | For each allowed path, the variables researchers may break results down by |
| **Thresholds** | The disclosure controls for each allowed path (see below) |

![Statistic Access Rule editor showing Allowed Agents field and mean statistic configuration](assets/images/dataupload-statistic-access-rule.png)

### Thresholds

| Statistic | Threshold | Effect |
|---|---|---|
| Count, Mean | `minCount` | Results built from fewer than `minCount` records are withheld |
| Standard deviation | `minCount`, `minDistinctValues` | Also withheld when there are fewer than two values, or fewer than `minDistinctValues` distinct values |
| Kaplan–Meier | `k-anonymity` | Each released curve must contain at least `k-anonymity` participants |

For grouped queries, thresholds apply to **every cell**. Cells below the threshold are suppressed and reported to the researcher as suppressed; the remaining cells are released.

Use at least the minimum count your governance framework requires (the pilot guidance sets 3 in the UK). For sensitive cohorts, rare categories, and survival curves, use a higher threshold, and allow only the group-by variables you need: every extra breakdown makes cells smaller.

### Editing a rule

1. Enter a researcher's WebID under **Allowed Agents** and click **Add Agent**. Remove any agents who should not have access.
2. Under each statistic, add, edit or remove allowed paths, choosing the fields from the plugin's shortcuts.
3. For each allowed path, choose the permitted group-by fields and set the threshold.
4. Click **Save Changes**.

### Example policy

> Researchers Alice and Bob may count participants by gene and gender, and compute means and standard deviations of baseline age and MFM32 score by gene, as long as every cell has at least 5 participants. No one may retrieve a single row of data.

---

## 5. Share the dataset URL

Each dataset has a stable URL that researchers use as the `resource_uri` of a query target. Click **Copy data url** next to the dataset in the dashboard and send it to the researchers listed in the rule.
