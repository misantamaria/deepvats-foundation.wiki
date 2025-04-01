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