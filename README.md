<table align="center">
  <tr><td>
    <img src="https://static.wixstatic.com/media/5822b5_0bd17f6c7c01469b942cd357fc349808~mv2.png/v1/fill/w_195,h_90,al_c,q_85,usm_0.66_1.00_0.01/logo-white_PNG.webp">
  </td></tr>
  <tr><td>
    <a href=https://www.biologit.com>biologit</a>
  </td></tr>
</table>


# Model FactSheets

In this repository you will find AI factsheets released by biologit. A model factsheet describes key characteristics of an AI system such as how data was curated, the model design decisions, its intended use and trade offs.

The repository is structured as follows:

``` 
<root>
  +--- <product>
     +---- <release>
```

### MLM-AI FactSheets
* [**1.1.14.4 (Jan-23)**](https://github.com/biologit-engineering/factsheets/tree/main/mlm-ai/PROD14)
* [**1.0.5.1 (Jun-22)**](https://github.com/biologit-engineering/factsheets/tree/main/mlm-ai/PROD5)
* [**BETA2 (Sep-21)**](https://github.com/biologit-engineering/factsheets/tree/main/mlm-ai/BETA2)

**Dataset splits on page 3.** For PROD14 and PROD5, the 10% in section 3.1 corresponds to the combined validation and test sets. Section 3.3 lists them separately. The test set alone accounts for about 5% of abstracts in each release.

| Release | Validation | Test | Total abstracts |
| --- | ---: | ---: | ---: |
| 1.1.14.4 (PROD14) | 1,358 | 1,359 | 27,161 |
| 1.0.5.1 (PROD5) | 1,338 | 1,339 | 26,761 |

## About biologit MLM-AI

For more details about biologit MLM-AI, please see:
* [biologit MLM-AI - Concepts](https://docs.biologit.com/more-help/mlm-ai-concepts)

## FactSheets and AI Documentation Initiatives

* AI FactSheets 360 in IBM Research - https://aifs360.mybluemix.net/introduction
* AboutML - The Partnership on AI - https://partnershiponai.org/workstream/about-ml/
