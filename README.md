flowchart TD

A[Greeting client] --> B{Has a candidate?}

B -- No --> C[Offer maids.cc<br>Explain benefits]
C --> D[Client rejects]
C --> E[Client wants to sign]

B -- Yes --> E

E --> F{New visa or Renewal?}
F --> G[Explain prices]
G --> H[Explain direct debit<br>+ 1000 AED salary]

H --> I{Maid inside UAE?}

I -- Outside --> J[Explain outside assistance<br>Fees & total]
I -- Inside --> K[Calculate overstaying fees<br>Gov message follows]

J --> L[Visa under maids.cc guarantee]
K --> L

L --> M{Questions?}
M -- Yes --> E
M -- No --> N[Wait for payment proof]

N --> O[Create ERP profile]
O --> P[Send agreement & receipt]
