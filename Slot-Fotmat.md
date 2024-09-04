Heavy Uplink Slot format

tutorial from: https://github.com/srsran/srsRAN_Project/discussions/668 
- explanation of K2 and K1: https://github.com/user-attachments/files/15786404/2024_05_SRS_OsmoDevCon24.pdf 

gNB's config for UL heavy scenario
```
cell_cfg:
  pdsch:
    olla_target_bler: 0.1
    mcs_table: qam256
  pusch:
    olla_target_bler: 0.1
    mcs_table: qam256
    min_k2: 2
  pucch:
    min_k1: 2
  tdd_ul_dl_cfg:
    dl_ul_tx_period: 10
    nof_dl_slots: 2
    nof_dl_symbols: 10
    nof_ul_slots: 7
    nof_ul_symbols: 0
```

speedtest of CPE (UE) \
<img src="https://github.com/user-attachments/assets/b16c0c06-8597-4400-a50a-8140c887beb5" width="25%" height="auto">



