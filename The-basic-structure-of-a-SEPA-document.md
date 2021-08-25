In terms of content, a SEPA document consists of a group header (*GroupHeader*) which contains one or more payment instructions  (*PaymentInstructionInfo*). Each payment instruction in turn contains one or more transactions (*TransactionInfo*). A single SEPA file can only contain transactions of the same type (CDD or CCT).  
The exact internal structure of the XML file is not relevant for the use of this component and would be rather confusing at this point. 

![SEPADoc-Basic-Structure](./images/SEPADoc-Basic-Structure.png)

## Group Header
Contains a set of characteristics shared by all individual transactions included in the document.
- The name of the initiator of the document.  
  > In the payment context, this can either be the debtor(CCT)/creditor(CDD) or the party that initiates the payment on behalf of the debtor/creditor.
- An unique identifier to avoid multiple processing (if not set, an internal unique value is generated).
- The timestamp when the document was created.
- The number of transactions and a controt sum (generated internaly).

The SEPA definition also allows a detailed identification of the initiator through a structure called ìd`. Since this identification is verry complex and is marked as not recomendet in the specification, this module don't support this method.


## Payment Instruction Info
Set of characteristics that applies to the debit(CCT)/credit(CDD) side of the payment transactions included in this payment information block.
- The name of the debtor/creditor reference party.
- IBAN and BIC.
- The number of transactions the block contains and a controt sum (generated internaly).

for CDD additional informations needed:
- The Creditor Scheme Identification (CI)
- The requested collection date.
  > Banks are not obliged to process order data that was submitted more than 15 calendar days BEFORE the due date.
- The sequence type (FRST, RCUR, OOFF, FNAL).
  > As of November 20, 2016, the distinction between first and subsequent direct debits no longer applies. Therefore it is also allowed to mark an 
    initial debit (FRST) with RCUR.

particularities for CCT
- The rquested execution date for the payment.



