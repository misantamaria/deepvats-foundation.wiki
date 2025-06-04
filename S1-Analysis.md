# Analysis of S1
## S1 description
![s1_segments](https://github.com/user-attachments/assets/97984adb-c53a-46c3-ba55-f7c529eae3b8)
S1 is a synthetic dataset created through ```https://github.com/misantamaria/deepvats-foundation/blob/master/nbs/_synthetic_data.ipynb``` to analyze the power of the embeding space to show time series segments. As the image above show, it is defined to have four clearly defined segments:
<table style="width:100%; border-collapse: collapse; text-align: center;">
  <thead>
    <tr style="background-color: #264653; color: white;">
      <th style="padding: 8px; border: 1px solid #ddd;">Segment</th>
      <th style="padding: 8px; border: 1px solid #ddd;">Start date</th>
      <th style="padding: 8px; border: 1px solid #ddd;">End date</th>
      <th style="padding: 8px; border: 1px solid #ddd;">Days</th>
      <th style="padding: 8px; border: 1px solid #ddd;">Hours</th>
      <th style="padding: 8px; border: 1px solid #ddd;">Minutes</th>
      <th style="padding: 8px; border: 1px solid #ddd;">Timestamps</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 8px; border: 1px solid #ddd;">$df_1$</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-01 00:00</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-08 11:59</td>
      <td style="padding: 8px; border: 1px solid #ddd;">7.5</td>
      <td style="padding: 8px; border: 1px solid #ddd;">180</td>
      <td style="padding: 8px; border: 1px solid #ddd;">10800</td>
      <td style="padding: 8px; border: 1px solid #ddd;">540</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #ddd;">$df_2$</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-08 12:00</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-14 23:59</td>
      <td style="padding: 8px; border: 1px solid #ddd;">6.5</td>
      <td style="padding: 8px; border: 1px solid #ddd;">156</td>
      <td style="padding: 8px; border: 1px solid #ddd;">9360</td>
      <td style="padding: 8px; border: 1px solid #ddd;">465</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #ddd;">$df_3$</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-15 00:00</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-24 23:59</td>
      <td style="padding: 8px; border: 1px solid #ddd;">10</td>
      <td style="padding: 8px; border: 1px solid #ddd;">240</td>
      <td style="padding: 8px; border: 1px solid #ddd;">1440</td>
      <td style="padding: 8px; border: 1px solid #ddd;">720</td>
    </tr>
    <tr>
      <td style="padding: 8px; border: 1px solid #ddd;">$df_4$</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-25 00:00</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-28 23:59</td>
      <td style="padding: 8px; border: 1px solid #ddd;">4</td>
      <td style="padding: 8px; border: 1px solid #ddd;">96</td>
      <td style="padding: 8px; border: 1px solid #ddd;">57600</td>
      <td style="padding: 8px; border: 1px solid #ddd;">288</td>
    </tr>
    <tr style="background-color: #FFECB3; font-weight: bold;">
      <td style="padding: 8px; border: 1px solid #ddd;">Complete</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-01 00:00</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2022-03-28 23:59</td>
      <td style="padding: 8px; border: 1px solid #ddd;">28</td>
      <td style="padding: 8px; border: 1px solid #ddd;">672</td>
      <td style="padding: 8px; border: 1px solid #ddd;">40320</td>
      <td style="padding: 8px; border: 1px solid #ddd;">2013</td>
    </tr>
  </tbody>
</table>

In the original analysis, the masked autoencoder architecture showed a great performance on detecting all the segments showin gthe changepoints as extreme points in the clusters joining three big clusters between them: 
![image](https://github.com/user-attachments/assets/3b483a97-9e4e-46ea-a847-b30bad94843f)

This experimentation was done using, in inference, a window size ```w = 54```, stride ```s = 2``` and UMAP
as algorithm to project the embeddings. As our previous scalability and stability analysis showed, it is a better option using UMAP followed by PCA in their GPU version. Thus, to test MOMENT on the detection of the segments of ```S1``` we use ```w = 54```, ```s = 2``` and PCA followed by UMAP.

## Paper experimentation
This are the images for S1 for MOMENT used for the research paper without the preprocessing.

### MOMENT-small
##### Global view
![ratio_1](https://github.com/user-attachments/assets/eff875b8-3746-4655-933a-a6c676b755ef)
![ratio_02](https://github.com/user-attachments/assets/73f62795-b3d3-47ce-b11e-b782d8a3cd6c)
![1](https://github.com/user-attachments/assets/89968dc0-4f89-470d-bb5f-88a74eb7928f)
![2](https://github.com/user-attachments/assets/b9cdc0cb-6a73-4ca2-b799-fb603d43a57f)
![3](https://github.com/user-attachments/assets/a6016593-2084-4c60-8c58-44dd57a973f7)
![4](https://github.com/user-attachments/assets/663ce68e-ffcf-4502-a894-bc0a6e417055)
![5](https://github.com/user-attachments/assets/790dec7f-231d-4373-90ba-3c0060f0566b)

#### Zero-shot
##### Cluster 1
![1](https://github.com/user-attachments/assets/4733f655-53b1-46fe-9c6a-2aabc61279ac)
![2](https://github.com/user-attachments/assets/8785817a-447d-4f0c-be5d-45379a472ffa)
![3](https://github.com/user-attachments/assets/2d470ea2-7f4a-4024-8458-a15b5a04e2d7)
![5](https://github.com/user-attachments/assets/61ebb396-4439-472c-bac9-be667827587f)
##### Cluster 2
![1](https://github.com/user-attachments/assets/38381cd0-b53c-4ea0-a694-2554812218ca)
![2](https://github.com/user-attachments/assets/ddb1f8b6-dbc8-485c-b1f9-6031d384cb7a)
##### Cluster 3
![ratio_1](https://github.com/user-attachments/assets/2363bc0f-7e39-44e3-93af-1c403fd558aa)
![ratio_02](https://github.com/user-attachments/assets/75ac6e82-0bf7-43c2-8081-b9166d80d6da)
![1](https://github.com/user-attachments/assets/457097b5-6c71-4af9-90fa-024e90f165eb)
![2](https://github.com/user-attachments/assets/b9c05111-90ab-4d66-a4ff-7772d18cfdb1)
![3](https://github.com/user-attachments/assets/e9ea2a52-61d3-4b6c-90e7-458e90a71d62)
![4](https://github.com/user-attachments/assets/b60f62ee-c30a-4b03-82a5-89711773d165)
##### Cluster 4
![g2 etsisi upm es_8868_ (31)](https://github.com/user-attachments/assets/58c70f7f-6963-412a-b171-238416a6444a)
![g2 etsisi upm es_8868_ (32)](https://github.com/user-attachments/assets/08a69be8-9a44-4ea4-8279-48f3df8f9513)
![g2 etsisi upm es_8868_ (33)](https://github.com/user-attachments/assets/d5af5dad-3a42-474d-a998-416b32a5fd8a)
![g2 etsisi upm es_8868_ (34)](https://github.com/user-attachments/assets/72652b89-0fd9-43db-a9a0-0bcb44cec085)
![g2 etsisi upm es_8868_ (35)](https://github.com/user-attachments/assets/1f767b31-c8b7-4d0a-ba3f-7e26d1acac73)
![g2 etsisi upm es_8868_ (36)](https://github.com/user-attachments/assets/3270e2e6-f2bd-43b0-ae6e-279871c442a3)
![g2 etsisi upm es_8868_ (37)](https://github.com/user-attachments/assets/6107a157-de44-4387-b09f-08d85a923efc)
![g2 etsisi upm es_8868_ (38)](https://github.com/user-attachments/assets/1bdd4594-3b81-4ece-8288-268c8082607f)

##### Cluster 5
![g2 etsisi upm es_8868_ (31)](https://github.com/user-attachments/assets/8b9452fb-e524-4c98-a9ab-dfa4393f2df9)
![g2 etsisi upm es_8868_ (32)](https://github.com/user-attachments/assets/7858ff0e-2bfd-4b0e-bb61-501af781b9e2)
![g2 etsisi upm es_8868_ (33)](https://github.com/user-attachments/assets/785e929f-c1c5-4015-beee-65c2e786ecba)
![g2 etsisi upm es_8868_ (34)](https://github.com/user-attachments/assets/9718fc6b-b627-4709-9549-5c29174ef290)
![g2 etsisi upm es_8868_ (35)](https://github.com/user-attachments/assets/a0ac53c6-b722-4cbc-a91a-460a1ac04d28)
![g2 etsisi upm es_8868_ (36)](https://github.com/user-attachments/assets/208da440-3d99-4ae5-a6ae-8a758ec8fbfe)
![g2 etsisi upm es_8868_ (37)](https://github.com/user-attachments/assets/8790dbcf-ecfa-41da-8d71-0f60b12fcdd1)
![g2 etsisi upm es_8868_ (38)](https://github.com/user-attachments/assets/4575b3c1-dce9-4fe8-a155-5369ce1ef6bd)
![g2 etsisi upm es_8868_ (39)](https://github.com/user-attachments/assets/83cdf0a2-0726-442b-9d1e-6ae1d7265b23)



The rest of images are saved at ```paper_imgs``` folder.