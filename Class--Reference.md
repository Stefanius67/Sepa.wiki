# SEPA XML Generator


### Namespace: \SKien\Sepa

#### Classes

| Class | Description |
|---    |---          |
| [Sepa](./Class-Sepa) | package to create sepa-xml File|
| [SepaDoc](./Class-SepaDoc) | Main class representing Sepa-Document|
| [SepaPmtInf](./Class-SepaPmtInf) | Class representing Payment Instruction Info (PII)|
| [SepaTxInf](./Class-SepaTxInf) | Class representing transaction (used for CreditTransferTx and DirectDebitTx)|


#### Traits

| Trait | Description |
|---    |---          |
| [SepaHelper](./Trait-SepaHelper) | Helper trait containing some methods used by multiple classes in package|




### Namespace: \SKien\Sepa\CntryValidation

#### Classes

| Class | Description |
|---    |---          |
| [SepaCntryValidationAT](./Class-SepaCntryValidationAT) | Validation class for austrian IBAN and CI|
| [SepaCntryValidationBE](./Class-SepaCntryValidationBE) | Validation class for belgian IBAN and CI|
| [SepaCntryValidationBase](./Class-SepaCntryValidationBase) | Base class for country specific validation for IBAN, BIC and CI|
| [SepaCntryValidationCH](./Class-SepaCntryValidationCH) | Validation class for swiss IBAN and CI|
| [SepaCntryValidationDE](./Class-SepaCntryValidationDE) | Validation class for german IBAN and CI|
| [SepaCntryValidationEE](./Class-SepaCntryValidationEE) | Validation class for estonian IBAN and CI|
| [SepaCntryValidationFR](./Class-SepaCntryValidationFR) | Validation class for french IBAN and CI|
| [SepaCntryValidationGB](./Class-SepaCntryValidationGB) | Validation class for great britain IBAN and CI|
| [SepaCntryValidationIT](./Class-SepaCntryValidationIT) | Validation class for italian IBAN and CI|
| [SepaCntryValidationLU](./Class-SepaCntryValidationLU) | Validation class for luxembourgian IBAN and CI|



#### Interfaces

| Interface | Description |
|---    |---          |
| [SepaCntryValidation](./Interface-SepaCntryValidation) | Interface for the country specific validation classes.|



