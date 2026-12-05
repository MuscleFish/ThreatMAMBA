# What is ThreatMAMBA

ThreatMAMBA is an end-to-end HGNN cyber threat attribution model, which can provide attackers' TTPs and identification

# What we have here

In this library, we will provide the datasets we used.

- `CTI2TTPs.csv`: the dataset includes the Mitre ATT&CK V14 procedure examples and their belonging techniques and tactics
- `CTI2Attacker.csv/xlsx`: this dataset includes the original Cyber Threat Intelligence Reports and their belonging attackers
- `cleaned_CTI2Attacker.csv\xlsx`: remove non-CTI documents
- `CTI2Attacker_TTP.csv/xlsx`: extract all TTPs in cleaned_CTI2Attacker
- `TTP_Group_Contribution.csv/xlsx`: the importance of TTPs in identifying Attackers extracted by ThreatMAMBA
- `CTI2Attacker_TTP_GroupState.xlsx`: the group behavior patterns extracted by ThreatMAMBA.
  - You can edit the `pie-node-ttp-state-graph.temp.html` and replace `ttp_state_data` with the values from `CTI2Attacker_TTP_GroupState`'s column `group_state_ttp`
  - Some CTIs with less than 2 TTPs don't have their `group_state_ttp`
- `ioc_graphs_final.jsonl`: IOCs and Relations extracted by IOCHunter from `cleaned_CTI2Attacker.csv\xlsx`
- `ioc_aggregate_final.json`: graph infomation extracted by IOCHunter from `cleaned_CTI2Attacker.csv\xlsx`

# Citation

```bibtex
@ARTICLE{11488622,
  author={Ge, Wenhan and Wang, Junfeng and Cui, Zeyuan and Fang, Zhiyang and Zhan, Weilu},
  journal={IEEE Transactions on Information Forensics and Security}, 
  title={ThreatMAMBA: Achieving High-Robustness Cyber Threat Attribution During the Evolution of Attacks}, 
  year={2026},
  volume={21},
  number={},
  pages={4386-4401},
  doi={10.1109/TIFS.2026.3685967}}
```
