# **Chapter 5** - Health Informatics Use-case application

## 5.1 Data Description

### Outpatient Appointment Scheduling System
Outpatient clinics commonly use an appointment scheduling system to manage patients’ access to the care provider. From a clinic’s perspective, a scheduling system can smooth patient demand by matching appointment requests to available capacity, thereby effectively utilizing resources such as physicians, nurses, and medical equipment. From the patient’s perspective, the scheduling system has the potential to reduce their waiting time at the clinic through proper planning and allocation of resources. Thus, the goal is to design an AS that minimizes the system’s risk (a loss function that considers the interests of 
both service provider and patient).

### Patient No-show - Major Challenge for Designing Scheduling System
However, the prevalence of no-shows, where patients miss a scheduled appointment without providing prior notice to the healthcare provider, poses a significant challenge for effective scheduling. No-show contributes to underutilized resources, reduced patient access, and lower revenue. For example, each unused time slot results in a clinic losing $200 in revenue, and the US healthcare system is estimated to lose **$150 billion** due to no-shows every year.

### Common Practice to Tackle No-Shows
Clinics divide their daily operating hours into smaller equal time periods called **slots**. The scheduling system is built by assigning patients to these slots. To handle no-shows, most hospitals tend to double-book (providing 2 patients with the same appointment slot) by scheduling more than their capacity. They consider all patients to have the same no-show probability (i.e., homogeneous) and overbook by a flat overbooking percentage which often equals to the average no-show rate of the clinic. For example, if the clinic has capacity to serve 10 patients everyday and experiences an average no-show rate of 30%, then the clinic schedules 13 patients to compensate for anticipated no-shows. The 3 additional patients may be double-booked from the beginning of the clinic session or can also be randomly double-booked throughout the clinic session. Nevertheless, such an approach **might not be effective**. This is because prior research has shown that the patient no-show behaviour is not homogenous and depends on an individual patient. 

### Lab Objective
Predicting the likelihood of a patient's show or no-show status can help schedulers to effectively allocate available capacity. For instance, if a patient is very likely to miss an appointment, then it would be more appropriate to double-book that patient to slot that has another patient who is likely to arrive for the appointment. This could achieve better balance of the clinic access, patient waiting time and doctor idle time. To this end, the tasks (key research questions) for this lab are as follows:

1. Can machine learning algorithms be used to accurately predict patient's no-show risk using historical data available in the clinic's electronic medical records (EMR)?
2. Which features/variables are important in predicting patient no-shows?


This dataset consists of information of about 20,000 medical appointments. The dataset consists of 13 columns:

**Independent Variables/Features**
1. **Age:** Age of each patient (in years).

2. **Gender:** Gender of the patient (M or F)

3. **DOW:** The day of the week on which the appointment is scheduled (Monday, Tuesday,..., Sunday).

4. **LeadTime:** Number of days between the appointment request date and actual appointment date.

5. **SMS_received:** It indicates whether the patient received SMS or not (0 = No, 1 = Yes).

6. **Scholarship:** Indicates whether the patient is enrolled in government welfare program or not (0 = No, 1 = Yes).

7. **Smoking_Status:** Indicates whether the patient smokes or not (0 = No, 1 = Yes).

8. **Hypertension:** It indicates whether the patient suffers from Hipertension or not (0 = No, 1 = Yes).

9. **Diabetes:** It indicates whether the patient suffers from Diabetes or not (0 = No, 1 = Yes).

10. **Alcoholism:** It indicates whether the patient suffers from Alcoholism or not (0 = No, 1 = Yes).

11. **Tuberculosis:** Indicates whether the patient suffers from Tuberculosis or not (0 = No, 1 = Yes).

12. **Disability:** Total number of disabilities experienced by the individual (Integer). 


**Outcome Variable**

**Status:** Indicates whether the patient showed up for the appointment or not (Show-up or No-Show).

### 5.2 Build a Smart Scheduling Pipeline

In this example, we want to use machine learning classifiers namely Random Forest and Decision Tree classifiers for predicting a no-show for a patient. 

1. Let's assume we have a python image to use. It accepts a dataset of appointment schedules for patients. 
2. The dataset of patient appointment schedules will go through different preprocessing techniques, feature selection, training, and classifier testing. 
3. Implementing the smart scheduling component.

For implementing the classifiers, we curate the dataset with several steps. If the value against a column name is 0 then that column does not contain any missing value. Otherwise, the number of missing values for that column is displayed. In this case, we do not have any missing values. Each variable can be categorized as continuous or discrete depending on the values it can contain. For instance, the variable "Gender" is categorical since it can either be "M" or "F". On the other hand, the variable "Age" is a continuous variable since it is not restricted to predefined categories. Note that "category" refers to a categorical data type in Python and "int64" refers to continuous variables. Python has  identified the variable "Gender" and "DOW as objects as these columns have text instead of numbers. All the other variables are classified as continuous. 

In particular, the variables "SMS_received", "Scholarship", "Smoking_Status", "Hypertension", "Diabetes", "Alcoholism", "Tuberculosis" are **incorrectly classified** as continuous. Therefore, we must first fix these variables to categorical. 
The categorical variables must be coded before being fed into the machine learning model for training. One hot encoding creates new (binary) columns, indicating the presence of each possible value from the original data. Let's work through an example. One hot encoding is the most widespread approach, and it works very well unless your categorical variable takes on a large number of values (i.e. you generally would not do it for variables taking more than 15 different values.)

<p align="center"> <img src="../img/Encoding.png" width="600px"></p>

Every time we one-hot encode variables, we face multicollinearity issue, a statistical concept where several independent variables in a model are correlated. If the variables are correlated, it will become difficult for the model to tell how strongly a particular variable affects the outcome. This is especially problematic for regression models. One way to overcome this issue is by dropping one of the generated columns. For example, we can drop either Gender_F or Gender_M without potentially losing any information. In this case, we are setting the paramter "drop_first = True", indicating that the first encoded column must be dropped.

All these processes mentioned have been done by defining a function named Preprocess that goes through the dataset, checks the data types, converts them to required format. The features in the dataset that are not continuous in nature are converted into One-hot encoded binary features that can be used in the model. 

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> Every step through the pipeline must be inserted as a function and then converted into container functions that feed in the pipeline to streamline into the process. 
</blockquote>

### 5.2.1: Create Python Functions to Wrap Your Component

```python
import kfp
import kfp.dsl as dsl
import kfp.notebook
import kfp.components as comp
from kfp import compiler
from kfp.components import func_to_container_op, InputPath, OutputPath
from kubernetes import client as k8s_client
```


```python
def Preprocess(out_dir: OutputPath(str),dataOrigin:str):
    import pandas as pd
    import os 
    
    dataURL = "https://raw.githubusercontent.com/Durbek-Gafur/noshowdata/main/"+dataOrigin
    NoShowData = pd.read_csv(dataURL)
    #Convert the variable "Gender" to category
    NoShowData['Gender'] = NoShowData['Gender'].astype('category')

    #Convert the variable "DOW" to category
    NoShowData['DOW'] = NoShowData['DOW'].astype('category')

    #Convert the variable "SMS_received" to category
    NoShowData['SMS_received'] = NoShowData['SMS_received'].astype('category')

    #Convert the variable "Scholarship" to category
    NoShowData['Scholarship'] = NoShowData['Scholarship'].astype('category')

    #Convert the variable "Smoking_Status" to category
    NoShowData['Smoking_Status'] = NoShowData['Smoking_Status'].astype('category')

    #Convert the variable "Hypertension" to category
    NoShowData['Hypertension'] = NoShowData['Hypertension'].astype('category')

    #Convert the variable "Diabetes" to category
    NoShowData['Diabetes'] = NoShowData['Diabetes'].astype('category')

    #Convert the variable "Alcoholism" to category
    NoShowData['Alcoholism'] = NoShowData['Alcoholism'].astype('category')

    #Convert the variable "Tuberculosis" to category
    NoShowData['Tuberculosis'] = NoShowData['Tuberculosis'].astype('category')
    
    #Dummy code the columns
    try:
        NoShowData = pd.get_dummies(NoShowData,
        columns=["Gender","DOW","SMS_received", "Scholarship", "Smoking_Status", "Hypertension", "Diabetes", "Alcoholism", "Tuberculosis", "Status"],
        prefix=["Gender","DOW","SMS_received", "Scholarship", "Smoking_Status", "Hypertension", "Diabetes", "Alcoholism", "Tuberculosis", "Status"], 
                                 drop_first = True)
    except:
        NoShowData = pd.get_dummies(NoShowData,
        columns=["Gender","DOW","SMS_received", "Scholarship", "Smoking_Status", "Hypertension", "Diabetes", "Alcoholism", "Tuberculosis"],
        prefix=["Gender","DOW","SMS_received", "Scholarship", "Smoking_Status", "Hypertension", "Diabetes", "Alcoholism", "Tuberculosis"], 
                                 drop_first = True)
    NoShowData.to_csv(out_dir, index=False)
```

### 5.2.2: Feature Selection

```python
def SelectFeatureAndSplit(in_dir: InputPath(),
                          x_train: OutputPath(str), 
                          x_test: OutputPath(str),
                          y_train: OutputPath(str), 
                          y_test: OutputPath(str)):
    import pandas as pd
    import os 
    from sklearn.model_selection import train_test_split
    
    NoShowData = pd.read_csv(in_dir)
    NoShow_Predictors = pd.DataFrame(NoShowData.iloc[:,:-1])

    NoShow_Outcome = pd.DataFrame(NoShowData.iloc[:,-1])
    X_Train_NoShow, X_Test_NoShow, y_Train_NoShow, y_Test_NoShow = train_test_split(NoShow_Predictors, 
                                                                                    NoShow_Outcome, 
                                                                                    test_size=0.25, 
                                                                                    random_state=8810)
    X_Train_NoShow.to_csv(x_train, index=False)
    X_Test_NoShow.to_csv(x_test, index=False)
    y_Train_NoShow.to_csv(y_train, index=False)
    y_Test_NoShow.to_csv(y_test, index=False)
```
### 5.2.3: Split Data into Training and Testing

```python
def TrainClassifier(x_train_dir: InputPath(),y_train_dir: InputPath(), out_dir: OutputPath(str),classifierName:str):
    import pandas as pd
    import os 
    if classifierName == "DecisionTreeClassifier":
        from sklearn.tree import DecisionTreeClassifier as Classifier
    elif classifierName == "RandomForestClassifier":
        from sklearn.ensemble import RandomForestClassifier as Classifier
    import pickle
    
    X_Train_NoShow = pd.read_csv(x_train_dir)
    y_Train_NoShow = pd.read_csv(y_train_dir)
    DT_class_Noshow = Classifier()
    if classifierName == "DecisionTreeClassifier":
        DT_class_Noshow = DT_class_Noshow.fit(X_Train_NoShow, y_Train_NoShow)
    elif classifierName == "RandomForestClassifier":
        DT_class_Noshow = DT_class_Noshow.fit(X_Train_NoShow, y_Train_NoShow.values.ravel())
    
    with open(out_dir, 'wb') as handle:
        pickle.dump(DT_class_Noshow, handle)
```

```python
def TestClassifier(pickle_dir: InputPath(),x_test_dir: InputPath(),y_test_dir: InputPath(),classifierName: str) -> float:
    import pandas as pd
    import os 
    if classifierName == "DecisionTreeClassifier":
        from sklearn.tree import DecisionTreeClassifier as Classifier
    elif classifierName == "RandomForestClassifier":
        from sklearn.ensemble import RandomForestClassifier as Classifier
    from sklearn import metrics
    import pickle
    
    with open(pickle_dir, 'rb') as handle:
        DTclass = pickle.load(handle)
    X_Test_NoShow = pd.read_csv(x_test_dir)
    y_Test_NoShow = pd.read_csv(y_test_dir)
    
    y_pred_DT_class = DTclass.predict(X_Test_NoShow)
    fpr, tpr, thresholds = metrics.roc_curve(y_Test_NoShow, y_pred_DT_class, pos_label=1)
    auc_dt = metrics.auc(fpr, tpr)
    return float(auc_dt)
```
Now, we can use the trained classifier to make appointment scheduling decisions. When a patient calls for appointment, the ML model can predict if the patient is likely to miss or come for the appointment. This information can then be used to provide an appointment time to the patient using a sequencing and overbooking policy.

For the purpose of this lab, let us consider the following policies:
- Sequencing Policy: Assign low no-show risk (L) patients to the first available slot starting from the beginning of the schedule and high no-show risk (H) patients to the first available slot starting from the end of the clinic session (LLL...HH)
- Doublebooking Policy: Double booking occurs only if there are no empty slots to schedule a patient. The policy is to doublebook by combining low-risk (L) and high-risk (H) patients to the same slot. Also, the total double booked slots is restricted to 30% of the capacity, and the policy doublebooks the patient to the first available slot that meets the low-risk and high-risk combination criterion.

The clinic under consideration is assumed to have 10 slots (each patient is assigned to a slot) of 30-minute duration. The patient calls arrive one by one, and the following code gives the best slot position for each patient, thereby filling the schedule in an incremental manner. If a patient cannot be scheduled according to the sequencing and double booking policies for the given day, then they are deferred appointment for another day. 

### 5.2.4: Defining Smart scheduling

```python
def SmartScheduling(pickle_dir: InputPath(), data_dir: InputPath(),classifierName:str) -> str:
    import pandas as pd
    import numpy as np
    from sklearn import metrics
    import pickle
    
    with open(pickle_dir, 'rb') as handle:
        DTclass = pickle.load(handle)
        
    NoShowData_NewExamples = pd.read_csv(data_dir)
    #simulate 20 patient calls and predict their no-show risk
    tot_patients = 20
    deferred = 0 #initialize deferred to 0
    patient_info = NoShowData_NewExamples.sample(tot_patients) #randomly sample 20 patient from the excel file for scheduling
    risk_predictions = DTclass.predict(patient_info)

    #model parameters:
    tot_slots = 10 #total number of available slots for booking
    DB = 0 #initilize total double-booked slots to 0
    DB_max = 3 #only 3 slots can be double booked (30% of 10 slots)
    deferred = 0 #initialize deferred appointments to zero

    #initialize the appointment schedule
    appointment_schedule = np.empty((tot_slots))
    appointment_schedule[:] = np.NaN

    appointment_schedule_DB = np.empty((tot_slots))
    appointment_schedule_DB[:] = np.NaN

    slot_capacity = np.zeros((tot_slots))
    slot_capacity.fill(2) #no more than 2 patients per slot

    slot_risktype = np.zeros((tot_slots)) #risk type of patient scheduled in a slot
    slot_risktype.fill(2) 

    for p in range(tot_patients): #simulates sequential patient call-in. (i.e., for each patient calling for an appointment)
        assignment = 0
        if risk_predictions[p] == 1: #patient is low-risk
            for slot in range(tot_slots): #start from beginning to search for a slot
                if slot_capacity[slot] == 2 and assignment==0:
                    appointment_schedule[slot] = p
                    assignment = 1
                    slot_risktype[slot] = 1 #risk type of patient single booked in this slot is low-risk
                    slot_capacity[slot] = slot_capacity[slot] - 1

            if assignment == 0 and DB < DB_max: #scan for double-booking 
                for slot in range(tot_slots): #start from beginning to search for first feasible slot according to overbooking policy
                    if slot_capacity[slot] == 1 and slot_risktype[slot] == 0 and assignment==0:
                        appointment_schedule_DB[slot] = p
                        assignment = 1
                        slot_capacity[slot] = slot_capacity[slot] - 1
                        DB = DB + 1

            if assignment == 0: #if patient is still not scheduled then assign it to 
                deferred = deferred+1


        if risk_predictions[p] == 0: #patient is high-risk
            for slot in range(tot_slots-1,-1,-1): #start from end to search for a slot
                if slot_capacity[slot] == 2 and assignment==0:
                    appointment_schedule[slot] = p
                    assignment = 1
                    slot_risktype[slot] = 0 #risk type of patient single booked in this slot is high-risk
                    slot_capacity[slot] = slot_capacity[slot] - 1

            if assignment == 0 and DB < DB_max: #scan for double-booking 
                for slot in range(tot_slots-1,-1,-1): #start from beginning to search for first feasible slot according to overbooking policy
                    if slot_capacity[slot] == 1 and slot_risktype[slot] == 1 and assignment==0:
                        appointment_schedule_DB[slot] = p
                        assignment = 1
                        slot_capacity[slot] = slot_capacity[slot] - 1
                        DB = DB + 1

            if assignment == 0: #if patient is still not scheduled then assign it to 
                deferred = deferred+1
    with open('output.txt', 'w') as f:
        print(f"Schedule Generated: {appointment_schedule}\nDoubleBooked Slots: {appointment_schedule_DB}\nDeferred Patients: {deferred}",file=f)
        
    return f"Schedule Generated: {appointment_schedule}\nDoubleBooked Slots: {appointment_schedule_DB}\nDeferred Patients: {deferred}"
```

### 5.2.5: Getting Important features

```python
def GetImportantFeatures(pickle_dir: InputPath(), data_dir: InputPath(), classifierName: str ) -> str:
    import pandas as pd
    import os 
    import numpy as np
    import matplotlib.pyplot as plt 
    import pickle
    import sklearn
    
    with open(pickle_dir, 'rb') as handle:
        DTclass = pickle.load(handle)
    
    NoShowData = pd.read_csv(data_dir)
    features = list(NoShowData.columns[:-1])
    importances = DTclass.feature_importances_
    indices = np.argsort(importances)[::-1]
    plt.title('Feature Importances')
    r = ""
    for i in indices:
        r += f"{features[i]}\t:\t{importances[i]}\n"
            
    return r
```

### 5.2.6: Evaluating the classifiers

```python
def EvalClassifiers(r1:float, r2:float, pickle1: InputPath(),pickle2: InputPath(), out_dir: OutputPath(str)):
    import pickle
    import sklearn
    if r1>r2:
        p = pickle1
    else:
        p = pickle2
    with open(p, 'rb') as handle:
        DTclass = pickle.load(handle)
    with open(out_dir, 'wb') as handle:
        pickle.dump(DTclass, handle)
```

### 5.3 Containerize the operations

```python
return dsl.ContainerOp(....)
```

```python

preprocess_op = comp.func_to_container_op(Preprocess,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas'])  

selectFeatureAndSplit_op = comp.func_to_container_op(SelectFeatureAndSplit,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas','sklearn'])  

trainClassifier_op = comp.func_to_container_op(TrainClassifier,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas','sklearn'])  

testClassifier_op = comp.func_to_container_op(TestClassifier,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas','sklearn','pickle-mixin'])  

smartScheduling_op = comp.func_to_container_op(SmartScheduling,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas','sklearn','numpy','pickle-mixin']) 

getImportantFeatures_op = comp.func_to_container_op(GetImportantFeatures,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pandas','matplotlib','numpy','pickle-mixin','sklearn'])  

evalClassifiers_op = comp.func_to_container_op(EvalClassifiers,
                                              base_image='tensorflow/tensorflow:latest',
                                              packages_to_install=['pickle-mixin','sklearn'])  
```

In the previous code block we convert the defined functions to container operations and compile them in the *process*_op to feed into the pipeline.


```python
@dsl.pipeline(
    name="Smart Scheduling ",
    description="Smart Outpatient Appointment Scheduling System"
)
def smart_scheduling():
    
    # Pipeline's task 1 : Download and preprocess data
    preprocess_task = preprocess_op("No-show_Data.csv")
 
    # Pipeline's task 2 : Feature Selection and Split Data into Training and Testing
    selectFeatureAndSplit_task = selectFeatureAndSplit_op(preprocess_task.output)

    # Pipeline's task 3 : Decision Tree Classififer Training
    trainClassifier_op_DT_task = trainClassifier_op(selectFeatureAndSplit_task.outputs["x_train"],selectFeatureAndSplit_task.outputs["y_train"],"DecisionTreeClassifier")
 
    # Pipeline's task 3 : Random Forest Classifier Training
    trainClassifier_op_RF_task = trainClassifier_op(selectFeatureAndSplit_task.outputs["x_train"],selectFeatureAndSplit_task.outputs["y_train"],"RandomForestClassifier")

    # Pipeline's task 4 : Test Decision Tree Classififer 
    testClassifier_op_DT_task = testClassifier_op(trainClassifier_op_DT_task.output,selectFeatureAndSplit_task.outputs["x_test"],selectFeatureAndSplit_task.outputs["y_test"],"DecisionTreeClassifier")
 
    # Pipeline's task 4 : Test Random Forest Classifier 
    testClassifier_op_RF_task = testClassifier_op(trainClassifier_op_RF_task.output,selectFeatureAndSplit_task.outputs["x_test"],selectFeatureAndSplit_task.outputs["y_test"],"RandomForestClassifier")
    
    evalClassifiers_task = evalClassifiers_op(testClassifier_op_DT_task.output,testClassifier_op_RF_task.output,trainClassifier_op_DT_task.output,trainClassifier_op_RF_task.output)
    # Select Best Classifier 
    if evalClassifiers_task.output == trainClassifier_op_DT_task.output:
        best_classifier = "DecisionTreeClassifier"
    else:
        best_classifier = "RandomForestClassifier"
        
    # Pipeline's task 5 : Identify Variables Important for Predicting No-shows
    getImportantFeatures_task = getImportantFeatures_op(evalClassifiers_task.output,preprocess_task.output, best_classifier)
    
    # Pipeline's task 6 : Predict New Examples
    preprocess_new_task = preprocess_op("No-show_Data_Testing.csv")

    # Pipeline's task 7 : Smart Scheduling according to prediction
    smartScheduling_op(evalClassifiers_task.output, preprocess_new_task.output, best_classifier)
```

<p align="center"> <img src="../img/ppln 5.jpg" width="600px"></p>


### 5.4 Compile the Pipeline

Just as an example implementation done over calculating the sum pipeline, we use the same compiling mechanism for the smart scheduling pipeline.

```python
kfp.compiler.Compiler().compile(smart_scheduling, "smart_scheduling.zip")
```

We are using Option 1 above to highlight the Kubeflow Pipelines Python SDK.


### 5.5 Deploy Pipeline

Noted on the calculate sum pipelines about deployment, we will only show sdk usage here.


```python
EXPERIMENT_NAME = "Smart Scheduling Experiment 3"
client = kfp.Client()
try:
    experiment = client.get_experiment(experiment_name=EXPERIMENT_NAME)
except:
    experiment = client.create_experiment(EXPERIMENT_NAME)
my_run = client.run_pipeline(experiment.id, "smart-scheduling-pipeline", "smart_scheduling.zip")
```


### 5.5.1 See the results on the dashboard

See the result of the work.
In the picture below you can see how components are build and run one buy one.

Once all the components are ready, you can click on each of them and see inputs, outputs and results.

This step below is initializing the pipeline.


Preprocessing starts for the training and testing dataset.
<p align="center"> <img src="../img/ppln 1.jpg" width="600px"></p>

Feature selection on training dataset.

<p align="center"> <img src="../img/ppln 2.jpg" width="600px"></p>

The classifiers are trained simultaneously. Since we have two classifiers used, the workflow splits into two steps.
<p align="center"> <img src="../img/ppln 3.jpg" width="600px"></p>

We can observe the different components that are being used in the pipeline over at the dashboard.
<p align="center"> <img src="../img/ppln 4.jpg" width="600px"></p>

After the evaluation returning the best classifier, we implement that classifier in the preprocessed testing data.
<p align="center"> <img src="../img/ppln 5.jpg" width="600px"></p>

