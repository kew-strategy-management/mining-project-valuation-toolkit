# Mining Project Valuation Toolkit

Calculate NPV, check IRR and compare discount rates for a mine with annual cash flows.

[Download ZIP](https://github.com/kew-strategy-management/mining-project-valuation-toolkit/archive/refs/heads/main.zip), extract it and open **index.html** in your browser. No installation, account or server required. Inputs stay in the browser. Use Print to save a PDF.

## Reproduce the checks

Enter cash flows in USD millions. Period zero is today. Later amounts occur at year-end.

| Input | Discount rate | Expected output |
|---|---|---|
| -100, 60, 60 | 10% | NPV 4.13 million, IRR 13.07% |
| -100, 90 | 0% | NPV −10 million, IRR −10% |
| -100, 230, -132 | 10% | NPV 0, IRR withheld because both 10% and 20% are roots |

NPV discounts each flow by (1 + rate) raised to its period. For Excel use `=B2+NPV(B1,C2:D2)` with the rate in B1, initial investment in B2 and subsequent flows in C2 and D2. See [Microsoft’s timing convention](https://support.microsoft.com/en-us/excel/functions/npv-function).

The opening case uses invented figures. Its final outflow represents mine closure. IRR is restricted to conventional cash flows. The rate sensitivity holds all operating assumptions constant. This is an educational calculation, not an investment recommendation or a feasibility study.

---

[K.E.W Strategy Management · Further reading](https://www.kew-strategy-management.com/en/insight-npv-irr-mining-project-valuation)
