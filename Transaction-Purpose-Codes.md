If used, the purpose in the transaction info must contain one of the folling codes defined in ISO 20022.

<table>
    <tbody>
        <tr>
            <th>Code</th>
            <th>Class</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>BKDF</td>
            <td>Bank Debt</td>
            <td>Delayed draw funding. Certain issuers may utilize delayed draw loans whereby the lender is committed to fund cash within a specified period once a call is made by the issuer. The lender receives a fee for entering into such a commitment</td>
        </tr>
        <tr>
            <td>BKFE</td>
            <td>Bank Debt</td>
            <td>Bank loan fees. Cash activity related to specific bank loan fees, including (a) agent / assignment fees; (b) amendment fees; (c) commitment fees; (d) consent fees; (e) cost of carry fees; (f) delayed compensation fees; (g) facility fees; (h) fronting fees; (i) funding fees; (j) letter of credit assignment fees</td>
        </tr>
        <tr>
            <td>BKFM</td>
            <td>Bank Debt</td>
            <td>Bank loan funding memo. Net cash movement for the loan contract final notification when sent separately from the loan contract final notification instruction.</td>
        </tr>
        <tr>
            <td>BKIP</td>
            <td>Bank Debt</td>
            <td>Accrued interest payments. Specific to bank loans.</td>
        </tr>
        <tr>
            <td>BKPP</td>
            <td>Bank Debt</td>
            <td>Principal paydowns. Specific to bank loans</td>
        </tr>
        <tr>
            <td>CBLK</td>
            <td>Card Settlement</td>
            <td>A Service that is settling money for a bulk of card transactions, while referring to a specific transaction file or other information like terminal ID, card acceptor ID or other transaction details.</td>
        </tr>
        <tr>
            <td>CDCB</td>
            <td>Card Settlement</td>
            <td>Purchase of Goods and Services with additional Cash disbursement at the POI (Cashback)</td>
        </tr>
        <tr>
            <td>CDCD</td>
            <td>Card Settlement</td>
            <td>ATM Cash Withdrawal in an unattended or Cash Advance in an attended environment (POI or bank counter)</td>
        </tr>
        <tr>
            <td>CDCS</td>
            <td>Card Settlement</td>
            <td>ATM Cash Withdrawal in an unattended or Cash Advance in an attended environment (POI or bank counter) with surcharging.</td>
        </tr>
        <tr>
            <td>CDDP</td>
            <td>Card Settlement</td>
            <td>A combined service which enables the card acceptor to perform an authorisation for a temporary amount and a completion for the final amount within a limited time frame. Deferred Payment is only available in the unattended environment. Examples where this service is widely used are unattended petrol pumps and phone booths</td>
        </tr>
        <tr>
            <td>CDOC</td>
            <td>Card Settlement</td>
            <td>A service which allows the card acceptor to effect a credit to a cardholder' account. Unlike a Merchant Refund, an Original Credit is not preceded by a card payment. This service is used for example for crediting winnings from gaming.</td>
        </tr>
        <tr>
            <td>CDQC</td>
            <td>Card Settlement</td>
            <td>Purchase of Goods which are equivalent to cash like coupons in casinos.</td>
        </tr>
        <tr>
            <td>ETUP</td>
            <td>Card Settlement</td>
            <td>Transaction is related to a Service that is first reserving money from a card account and then is loading an e-purse application by this amount.</td>
        </tr>
        <tr>
            <td>FCOL</td>
            <td>Card Settlement</td>
            <td>A Service that is settling card transaction related fees between two parties.</td>
        </tr>
        <tr>
            <td>MTUP</td>
            <td>Card Settlement</td>
            <td>A Service that is first reserving money from a card account and then is loading a prepaid mobile phone amount by this amount.</td>
        </tr>
        <tr>
            <td>ACCT</td>
            <td>Cash Mgmt</td>
            <td>Transaction moves funds between 2 accounts of same account holder at the same bank.</td>
        </tr>
        <tr>
            <td>CASH</td>
            <td>Cash Mgmt</td>
            <td>Transaction is a general cash management instruction.</td>
        </tr>
        <tr>
            <td>COLL</td>
            <td>Cash Mgmt</td>
            <td>Transaction is a collection of funds initiated via a credit transfer or direct debit.</td>
        </tr>
        <tr>
            <td>CSDB</td>
            <td>Cash Mgmt</td>
            <td>Transaction is related to cash disbursement.</td>
        </tr>
        <tr>
            <td>DEPT</td>
            <td>Cash Mgmt</td>
            <td>Transaction is releted to a payment of deposit.</td>
        </tr>
        <tr>
            <td>INTC</td>
            <td>Cash Mgmt</td>
            <td>Transaction is an intra-company payment, ie, a payment between two companies belonging to the same group.</td>
        </tr>
        <tr>
            <td>INTP</td>
            <td>Cash Mgmt</td>
            <td>Transaction is a payment between two accounts belonging to the same party (intra-party payment), where party is a natural person (identified by a private ID, not organisation ID).</td>
        </tr>
        <tr>
            <td>LIMA</td>
            <td>Cash Mgmt</td>
            <td>Bank initiated account transfer to support zero target balance management, pooling or sweeping.</td>
        </tr>
        <tr>
            <td>NETT</td>
            <td>Cash Mgmt</td>
            <td>Transaction is related to a netting operation.</td>
        </tr>
        <tr>
            <td>BFWD</td>
            <td>Collateral</td>
            <td>Cash collateral related to any securities traded out beyond 3 days which include treasury notes, JGBs and Gilts.</td>
        </tr>
        <tr>
            <td>CCIR</td>
            <td>Collateral</td>
            <td>Cash Collateral related to a Cross Currency Interest Rate Swap, indicating the exchange of fixed interest payments in one currency for those in another.</td>
        </tr>
        <tr>
            <td>CCPC</td>
            <td>Collateral</td>
            <td>Cash Collateral associated with an ISDA or Central Clearing Agreement that is covering the initial margin requirements for OTC trades clearing through a CCP.</td>
        </tr>
        <tr>
            <td>CCPM</td>
            <td>Collateral</td>
            <td>Cash Collateral associated with an ISDA or Central Clearing Agreement that is covering the variation margin requirements for OTC trades clearing through a CCP.</td>
        </tr>
        <tr>
            <td>CCSM</td>
            <td>Collateral</td>
            <td>CCP Segregated initial margin: Initial margin on OTC Derivatives cleared through a CCP that requires segregation</td>
        </tr>
        <tr>
            <td>CRDS</td>
            <td>Collateral</td>
            <td>Cash collateral related to trading of credit default swap.</td>
        </tr>
        <tr>
            <td>CRPR</td>
            <td>Collateral</td>
            <td>Cash collateral related to a combination of various types of trades.</td>
        </tr>
        <tr>
            <td>CRSP</td>
            <td>Collateral</td>
            <td>Cash collateral related to cash lending/borrowing; letter of Credit; signing of master agreement.</td>
        </tr>
        <tr>
            <td>CRTL</td>
            <td>Collateral</td>
            <td>Cash collateral related to opening of a credit line before trading.</td>
        </tr>
        <tr>
            <td>EQPT</td>
            <td>Collateral</td>
            <td>Cash collateral related to trading of equity option (Also known as stock options).</td>
        </tr>
        <tr>
            <td>EQUS</td>
            <td>Collateral</td>
            <td>Cash collateral related to equity swap trades where the return of an equity is exchanged for either a fixed or a floating rate of interest.</td>
        </tr>
        <tr>
            <td>EXPT</td>
            <td>Collateral</td>
            <td>Cash collateral related to trading of an exotic option for example a non-standard option.</td>
        </tr>
        <tr>
            <td>EXTD</td>
            <td>Collateral</td>
            <td>Cash collateral related to trading of exchanged traded derivatives in general (Opposite to Over the Counter (OTC)).</td>
        </tr>
        <tr>
            <td>FIXI</td>
            <td>Collateral</td>
            <td>Cash collateral related to a fixed income instrument</td>
        </tr>
        <tr>
            <td>FWBC</td>
            <td>Collateral</td>
            <td>Cash collateral payment against a Master Forward Agreement (MFA) where the cash is held in a segregated account and is not available for use by the client. Includes any instruments with a forward settling date such TBAs, repurchase agreements and bond forwards</td>
        </tr>
        <tr>
            <td>FWCC</td>
            <td>Collateral</td>
            <td>Cash collateral payment against a Master Forward Agreement (MFA) where the cash is owned and may be used by the client when returned. Includes any instruments with a forward settling date such TBAs, repurchase agreements and bond forwards</td>
        </tr>
        <tr>
            <td>FWSB</td>
            <td>Collateral</td>
            <td>Any cash payment related to the collateral for a Master Agreement forward, which is segregated, and not available for use by the client. Example master agreement forwards include TBA, repo and Bond Forwards.</td>
        </tr>
        <tr>
            <td>FWSC</td>
            <td>Collateral</td>
            <td>Any cash payment related to the collateral for a Master agreement forward, which is owned by the client and is available for use by the client when it is returned to them from the segregated account. Example master agreement forwards include TBA, repo and Bond Forwards.</td>
        </tr>
        <tr>
            <td>MARG</td>
            <td>Collateral</td>
            <td>Daily margin on listed derivatives  not segregated as collateral associated with an FCM agreement. Examples include listed futures and options margin payments; premiums for listed options not covered in the MT54X message</td>
        </tr>
        <tr>
            <td>MBSB</td>
            <td>Collateral</td>
            <td>MBS Broker Owned Segregated (40Act/Dodd Frank) Cash Collateral - Any cash payment related to the collateral for a Mortgage Back Security, which is segregated, and not available for use by the client.</td>
        </tr>
        <tr>
            <td>MBSC</td>
            <td>Collateral</td>
            <td>MBS Client Owned Cash Segregated (40Act/Dodd Frank) Cash Collateral - Any cash payment related to the collateral for a Mortgage Back Security, which is owned by the client and is available for use by the client when it is returned to them from the segregated account</td>
        </tr>
        <tr>
            <td>MGCC</td>
            <td>Collateral</td>
            <td>Initial futures margin. Where such payment is owned by the client and is available for use by them on return</td>
        </tr>
        <tr>
            <td>MGSC</td>
            <td>Collateral</td>
            <td>Margin Client Owned Segregated Cash Collateral - Any cash payment related to the collateral for initial futures margin, which is owned by the client and is available for use by the client when it is returned to them from the segregated account.</td>
        </tr>
        <tr>
            <td>OCCC</td>
            <td>Collateral</td>
            <td>Client owned collateral identified as eligible for OCC pledging</td>
        </tr>
        <tr>
            <td>OPBC</td>
            <td>Collateral</td>
            <td>Cash collateral payment for OTC options associated with an FCM agreement. Where such payment is segregated and not available for use by the client</td>
        </tr>
        <tr>
            <td>OPCC</td>
            <td>Collateral</td>
            <td>Cash collateral payment for OTC options associated with an FCM agreement. Where such payment is not segregated and is available for use by the client upon return</td>
        </tr>
        <tr>
            <td>OPSB</td>
            <td>Collateral</td>
            <td>Option Broker Owned Segregated Cash Collateral - Any cash payment related to the collateral for an OTC option, which is segregated, and not available for use by the client.</td>
        </tr>
        <tr>
            <td>OPSC</td>
            <td>Collateral</td>
            <td>Option Client Owned Cash Segregated Cash Collateral - Any cash payment related to the collateral for an OTC option, which is owned by the client and is available for use by the client when it is returned to them from the segregated account</td>
        </tr>
        <tr>
            <td>OPTN</td>
            <td>Collateral</td>
            <td>Cash collateral related to trading of option on Foreign Exchange.</td>
        </tr>
        <tr>
            <td>OTCD</td>
            <td>Collateral</td>
            <td>Cash collateral related to Over-the-counter (OTC) Derivatives in general for example contracts which are traded and privately negotiated.</td>
        </tr>
        <tr>
            <td>REPO</td>
            <td>Collateral</td>
            <td>Cash collateral related to a repurchase agreement transaction.</td>
        </tr>
        <tr>
            <td>RPBC</td>
            <td>Collateral</td>
            <td>Bi-lateral repo broker owned collateral associated with a repo master agreement  GMRA or MRA Master Repo Agreements</td>
        </tr>
        <tr>
            <td>RPCC</td>
            <td>Collateral</td>
            <td>Repo client owned collateral associated with a repo master agreement  GMRA or MRA Master Repo Agreements</td>
        </tr>
        <tr>
            <td>RPSB</td>
            <td>Collateral</td>
            <td>Bi-lateral repo broker owned segregated cash collateral associated with a repo master agreement</td>
        </tr>
        <tr>
            <td>RPSC</td>
            <td>Collateral</td>
            <td>Repo client owned segregated collateral associated with a repo master agreement</td>
        </tr>
        <tr>
            <td>RVPO</td>
            <td>Collateral</td>
            <td>Cash collateral related to a reverse repurchase agreement transaction.</td>
        </tr>
        <tr>
            <td>SBSC</td>
            <td>Collateral</td>
            <td>Cash collateral related to a Securities Buy Sell Sell Buy Back</td>
        </tr>
        <tr>
            <td>SCIE</td>
            <td>Collateral</td>
            <td>Cash collateral related to Exotic single currency interest rate swap.</td>
        </tr>
        <tr>
            <td>SCIR</td>
            <td>Collateral</td>
            <td>Cash collateral related to Single Currency Interest Rate Swap.</td>
        </tr>
        <tr>
            <td>SCRP</td>
            <td>Collateral</td>
            <td>Cash collateral related to Combination of securities-related exposure types.</td>
        </tr>
        <tr>
            <td>SHBC</td>
            <td>Collateral</td>
            <td>Short Sale broker owned collateral associated with a prime broker agreement</td>
        </tr>
        <tr>
            <td>SHCC</td>
            <td>Collateral</td>
            <td>Short Sale client owned collateral associated with a prime brokerage agreement</td>
        </tr>
        <tr>
            <td>SHSL</td>
            <td>Collateral</td>
            <td>Cash Collateral related to a Short Sell</td>
        </tr>
        <tr>
            <td>SLEB</td>
            <td>Collateral</td>
            <td>Cash collateral related to Securities lending and borrowing.</td>
        </tr>
        <tr>
            <td>SLOA</td>
            <td>Collateral</td>
            <td>Cash collateral related to a Secured loan.</td>
        </tr>
        <tr>
            <td>SWBC</td>
            <td>Collateral</td>
            <td>Cash collateral payment for swaps associated with an ISDA agreement. . Where such payment is segregated and not available for use by the client. Includes any cash collateral payments made under the terms of a CSA agreement for instruments such as swaps and FX forwards.</td>
        </tr>
        <tr>
            <td>SWCC</td>
            <td>Collateral</td>
            <td>Cash collateral payment for swaps associated with an ISDA agreement. Where such payment is not segregated and is available for use by the client upon return. Includes any cash collateral payments made under the terms of a CSA agreement for instruments such as swaps and FX forwards.</td>
        </tr>
        <tr>
            <td>SWPT</td>
            <td>Collateral</td>
            <td>Cash collateral related to an option on interest rate swap.</td>
        </tr>
        <tr>
            <td>SWSB</td>
            <td>Collateral</td>
            <td>Swaps Broker Owned Segregated Cash Collateral - Any cash payment related to the collateral for Swap margin, which is segregated, and not available for use by the client. This includes any collateral identified in a CSA agreement such as Swap or FX Forward collateral.</td>
        </tr>
        <tr>
            <td>SWSC</td>
            <td>Collateral</td>
            <td>Swaps Client Owned Segregated Cash Collateral - Any cash payment related to the collateral for Swap margin, which is owned by the client and is available for use by the client when returned from the segregated account. This includes any collateral identified in a CSA agreement such as Swap or FX Forward collateral.</td>
        </tr>
        <tr>
            <td>TBAS</td>
            <td>Collateral</td>
            <td>Cash collateral related to a To Be Announced (TBA)</td>
        </tr>
        <tr>
            <td>TBBC</td>
            <td>Collateral</td>
            <td>Cash collateral payment (segregated) for TBA securities associated with a TBA Master Agreement. Where such payment is segregated and not available for use by the client.</td>
        </tr>
        <tr>
            <td>TBCC</td>
            <td>Collateral</td>
            <td>Cash collateral payment (for use by client)for TBA securities associated with a TBA Master Agreement. Where such payment is not segregated and is available for use by the client upon return.</td>
        </tr>
        <tr>
            <td>TRCP</td>
            <td>Collateral</td>
            <td>Cash collateral related to a combination of treasury-related exposure types.</td>
        </tr>
        <tr>
            <td>AGRT</td>
            <td>Commercial</td>
            <td>Transaction is related to the agricultural domain.</td>
        </tr>
        <tr>
            <td>AREN</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment associated with an Account Receivable Entry</td>
        </tr>
        <tr>
            <td>BEXP</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment of business expenses.</td>
        </tr>
        <tr>
            <td>BOCE</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment associated with a Back Office Conversion Entry</td>
        </tr>
        <tr>
            <td>COMC</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment of commercial credit or debit. (formerly CommercialCredit)</td>
        </tr>
        <tr>
            <td>CPYR</td>
            <td>Commercial</td>
            <td>Transaction is payment of copyright.</td>
        </tr>
        <tr>
            <td>GDDS</td>
            <td>Commercial</td>
            <td>Transaction is related to purchase and sale of goods.</td>
        </tr>
        <tr>
            <td>GDSV</td>
            <td>Commercial</td>
            <td>Transaction is related to purchase and sale of goods and services.</td>
        </tr>
        <tr>
            <td>GSCB</td>
            <td>Commercial</td>
            <td>Transaction is related to purchase and sale of goods and services with cash back.</td>
        </tr>
        <tr>
            <td>LICF</td>
            <td>Commercial</td>
            <td>Transaction is payment of a license fee.</td>
        </tr>
        <tr>
            <td>MP2B</td>
            <td>Commercial</td>
            <td>A service which enables a user to use an app on its mobile to pay a merchant or other business payees by initiating a payment message. Within this context, the account information or an alias of the payee might be transported through different channels to the app, for example QR Code, NFC, Bluetooth, other Networks.</td>
        </tr>
        <tr>
            <td>POPE</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment associated with a Point of Purchase Entry.</td>
        </tr>
        <tr>
            <td>ROYA</td>
            <td>Commercial</td>
            <td>Transaction is the payment of royalties.</td>
        </tr>
        <tr>
            <td>SCVE</td>
            <td>Commercial</td>
            <td>Transaction is related to purchase and sale of services.</td>
        </tr>
        <tr>
            <td>SERV</td>
            <td>Commercial</td>
            <td>Transaction is related to service charges charged by a service provider.</td>
        </tr>
        <tr>
            <td>SUBS</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment of information or entertainment services either in printed or electronic form.</td>
        </tr>
        <tr>
            <td>SUPP</td>
            <td>Commercial</td>
            <td>Transaction is related to a payment to a supplier.</td>
        </tr>
        <tr>
            <td>TRAD</td>
            <td>Commercial</td>
            <td>Transaction is related to a trade services operation.</td>
        </tr>
        <tr>
            <td>CHAR</td>
            <td>Consumer</td>
            <td>Transaction is a payment for charity reasons.</td>
        </tr>
        <tr>
            <td>COMT</td>
            <td>Consumer</td>
            <td>Transaction is a payment used by a third party who can collect funds to pay on behalf of consumers, ie credit counseling or bill payment companies.</td>
        </tr>
        <tr>
            <td>MP2P</td>
            <td>Consumer</td>
            <td>A service which enables a user to use an app on its mobile to initiate moving funds from his/her bank account to another persons bank account while not using the account number but an alias information like an MSISDN as account addressing information in his/her app.</td>
        </tr>
        <tr>
            <td>ECPG</td>
            <td>E-Commerce</td>
            <td>E-Commerce payment with payment guarantee of the issuing bank.</td>
        </tr>
        <tr>
            <td>ECPR</td>
            <td>E-Commerce</td>
            <td>E-Commerce payment return.</td>
        </tr>
        <tr>
            <td>ECPU</td>
            <td>E-Commerce</td>
            <td>E-Commerce payment without payment guarantee of the issuing bank.</td>
        </tr>
        <tr>
            <td>EPAY</td>
            <td>E-Commerce</td>
            <td>Transaction is related to ePayment.</td>
        </tr>
        <tr>
            <td>CLPR</td>
            <td>Finance</td>
            <td>Transaction is a payment of car loan principal payment.</td>
        </tr>
        <tr>
            <td>COMP</td>
            <td>Finance</td>
            <td>Transaction is related to the payment of a compensation relating to interest loss/value date adjustment and can include fees.</td>
        </tr>
        <tr>
            <td>DBTC</td>
            <td>Finance</td>
            <td>Collection of funds initiated via a debit transfer.</td>
        </tr>
        <tr>
            <td>GOVI</td>
            <td>Finance</td>
            <td>Transaction is related to a payment of government insurance.</td>
        </tr>
        <tr>
            <td>HLRP</td>
            <td>Finance</td>
            <td>Transaction is related to a payment of housing loan.</td>
        </tr>
        <tr>
            <td>HLST</td>
            <td>Finance</td>
            <td>Transaction is related to the settlement of a home loan.</td>
        </tr>
        <tr>
            <td>INPC</td>
            <td>Finance</td>
            <td>Transaction is a payment of car insurance premium.</td>
        </tr>
        <tr>
            <td>INPR</td>
            <td>Finance</td>
            <td>Transaction is related to an insurance premium refund.</td>
        </tr>
        <tr>
            <td>INSC</td>
            <td>Finance</td>
            <td>Transaction is related to the payment of an insurance claim.</td>
        </tr>
        <tr>
            <td>INSU</td>
            <td>Finance</td>
            <td>Transaction is payment of an insurance premium.</td>
        </tr>
        <tr>
            <td>INTE</td>
            <td>Finance</td>
            <td>Transaction is payment of interest.</td>
        </tr>
        <tr>
            <td>LBRI</td>
            <td>Finance</td>
            <td>Transaction is a payment of labor insurance.</td>
        </tr>
        <tr>
            <td>LIFI</td>
            <td>Finance</td>
            <td>Transaction is a payment of life insurance.</td>
        </tr>
        <tr>
            <td>LOAN</td>
            <td>Finance</td>
            <td>Transaction is related to transfer of loan to borrower.</td>
        </tr>
        <tr>
            <td>LOAR</td>
            <td>Finance</td>
            <td>Transaction is related to repayment of loan to lender.</td>
        </tr>
        <tr>
            <td>PENO</td>
            <td>Finance</td>
            <td>Payment based on enforcement orders except those arising from judicial alimony decrees.</td>
        </tr>
        <tr>
            <td>PPTI</td>
            <td>Finance</td>
            <td>Transaction is a payment of property insurance.</td>
        </tr>
        <tr>
            <td>RELG</td>
            <td>Finance</td>
            <td>Transaction is for general rental/lease.</td>
        </tr>
        <tr>
            <td>RINP</td>
            <td>Finance</td>
            <td>Transaction is related to a payment of a recurring installment made at regular intervals.</td>
        </tr>
        <tr>
            <td>TRFD</td>
            <td>Finance</td>
            <td>Transaction is related to a payment of a trust fund.</td>
        </tr>
        <tr>
            <td>FORW</td>
            <td>Foreign Exchange</td>
            <td>FX trades with a value date in the future.</td>
        </tr>
        <tr>
            <td>FXNT</td>
            <td>Foreign Exchange</td>
            <td>FX netting if cash is moved by separate wire instead of within the closing FX instruction</td>
        </tr>
        <tr>
            <td>ADMG</td>
            <td>General</td>
            <td>Transaction is related to a payment associated with administrative management.</td>
        </tr>
        <tr>
            <td>ADVA</td>
            <td>General</td>
            <td>Transaction is an advance payment.</td>
        </tr>
        <tr>
            <td>BCDM</td>
            <td>General</td>
            <td>Transaction is the payment of a domestic bearer cheque.</td>
        </tr>
        <tr>
            <td>BCFG</td>
            <td>General</td>
            <td>Transaction is the payment of a foreign bearer cheque.</td>
        </tr>
        <tr>
            <td>BLDM</td>
            <td>General</td>
            <td>Transaction is related to a payment associated with building maintenance.</td>
        </tr>
        <tr>
            <td>BNET</td>
            <td>General</td>
            <td>Bond Forward pair-off cash net movement</td>
        </tr>
        <tr>
            <td>CBFF</td>
            <td>General</td>
            <td>Transaction is related to capital building fringe fortune, ie capital building in general</td>
        </tr>
        <tr>
            <td>CBFR</td>
            <td>General</td>
            <td>Transaction is related to capital building fringe fortune for retirement</td>
        </tr>
        <tr>
            <td>CCRD</td>
            <td>General</td>
            <td>Transaction is related to a payment of credit card account.</td>
        </tr>
        <tr>
            <td>CDBL</td>
            <td>General</td>
            <td>Transaction is related to a payment of credit card bill.</td>
        </tr>
        <tr>
            <td>CFEE</td>
            <td>General</td>
            <td>Transaction is related to a payment of cancellation fee.</td>
        </tr>
        <tr>
            <td>CGDD</td>
            <td>General</td>
            <td>Transaction is related to a direct debit where the mandate was generated by using data from a payment card at the point of sale.</td>
        </tr>
        <tr>
            <td>CORT</td>
            <td>General</td>
            <td>Transaction is related to settlement of a trade, e.g. a foreign exchange deal or a securities transaction.</td>
        </tr>
        <tr>
            <td>COST</td>
            <td>General</td>
            <td>Transaction is related to payment of costs.</td>
        </tr>
        <tr>
            <td>CPKC</td>
            <td>General</td>
            <td>Transaction is related to carpark charges.</td>
        </tr>
        <tr>
            <td>DCRD</td>
            <td>General</td>
            <td>Transaction is related to a debit card payment.</td>
        </tr>
        <tr>
            <td>DSMT</td>
            <td>General</td>
            <td>Transaction is the payment of a disbursement due to a specific type of printed order for a payment of a specified sum, issued by a bank or a post office (Zahlungsanweisung zur Verrechnung)</td>
        </tr>
        <tr>
            <td>DVPM</td>
            <td>General</td>
            <td>Code used to pre-advise the account servicer of a forthcoming deliver against payment instruction.</td>
        </tr>
        <tr>
            <td>EDUC</td>
            <td>General</td>
            <td>Transaction is related to a payment of study/tuition fees.</td>
        </tr>
        <tr>
            <td>FACT</td>
            <td>General</td>
            <td>Payment related to a factor update</td>
        </tr>
        <tr>
            <td>FAND</td>
            <td>General</td>
            <td>Financial aid by State authorities for abolition of consequences of natural disasters.</td>
        </tr>
        <tr>
            <td>FCPM</td>
            <td>General</td>
            <td>Transaction is the payment for late fees &amp; charges. E.g Credit card charges</td>
        </tr>
        <tr>
            <td>FEES</td>
            <td>General</td>
            <td>Payment of fees/charges.</td>
        </tr>
        <tr>
            <td>GIFT</td>
            <td>General</td>
            <td>Payment with no commercial or statutory purpose.</td>
        </tr>
        <tr>
            <td>GOVT</td>
            <td>General</td>
            <td>Transaction is a payment to or from a government department.</td>
        </tr>
        <tr>
            <td>ICCP</td>
            <td>General</td>
            <td>Transaction is reimbursement of credit card payment.</td>
        </tr>
        <tr>
            <td>IDCP</td>
            <td>General</td>
            <td>Transaction is reimbursement of debit card payment.</td>
        </tr>
        <tr>
            <td>IHRP</td>
            <td>General</td>
            <td>Transaction is payment for an installment/hire-purchase agreement.</td>
        </tr>
        <tr>
            <td>INSM</td>
            <td>General</td>
            <td>Transaction is related to a payment of an installment.</td>
        </tr>
        <tr>
            <td>IVPT</td>
            <td>General</td>
            <td>Transaction is the payment for invoices.</td>
        </tr>
        <tr>
            <td>MCDM</td>
            <td>General</td>
            <td>Transaction is the payment of a domestic multi-currency cheque</td>
        </tr>
        <tr>
            <td>MCFG</td>
            <td>General</td>
            <td>Transaction is the payment of a foreign multi-currency cheque</td>
        </tr>
        <tr>
            <td>MSVC</td>
            <td>General</td>
            <td>Transaction is related to a payment for multiple service types.</td>
        </tr>
        <tr>
            <td>NOWS</td>
            <td>General</td>
            <td>Transaction is related to a payment for type of services not specified elsewhere.</td>
        </tr>
        <tr>
            <td>OCDM</td>
            <td>General</td>
            <td>Transaction is the payment of a domestic order cheque</td>
        </tr>
        <tr>
            <td>OCFG</td>
            <td>General</td>
            <td>Transaction is the payment of a foreign order cheque</td>
        </tr>
        <tr>
            <td>OFEE</td>
            <td>General</td>
            <td>Transaction is related to a payment of opening fee.</td>
        </tr>
        <tr>
            <td>OTHR</td>
            <td>General</td>
            <td>Other payment purpose.</td>
        </tr>
        <tr>
            <td>PADD</td>
            <td>General</td>
            <td>Transaction is related to a pre-authorized debit origination</td>
        </tr>
        <tr>
            <td>PTSP</td>
            <td>General</td>
            <td>Transaction is related to payment terms specifications</td>
        </tr>
        <tr>
            <td>RCKE</td>
            <td>General</td>
            <td>Transaction is related to a payment associated with a re-presented check entry</td>
        </tr>
        <tr>
            <td>RCPT</td>
            <td>General</td>
            <td>Transaction is related to a payment of receipt.</td>
        </tr>
        <tr>
            <td>REBT</td>
            <td>General</td>
            <td>Transaction is the payment of a rebate.</td>
        </tr>
        <tr>
            <td>REFU</td>
            <td>General</td>
            <td>Transaction is the payment of a refund.</td>
        </tr>
        <tr>
            <td>RENT</td>
            <td>General</td>
            <td>Transaction is the payment of rent.</td>
        </tr>
        <tr>
            <td>REOD</td>
            <td>General</td>
            <td>Transaction is for account overdraft repayment</td>
        </tr>
        <tr>
            <td>RIMB</td>
            <td>General</td>
            <td>Transaction is related to a reimbursement of a previous erroneous transaction.</td>
        </tr>
        <tr>
            <td>RPNT</td>
            <td>General</td>
            <td>Bi-lateral repo interest net/bulk payment at rollover/pair-off or other closing scenarios where applicable</td>
        </tr>
        <tr>
            <td>RRBN</td>
            <td>General</td>
            <td>Cash payment resulting from a Round Robin</td>
        </tr>
        <tr>
            <td>RRCT</td>
            <td>General</td>
            <td>Transaction is related to a reimbursement for commercial reasons of a correctly received credit transfer.</td>
        </tr>
        <tr>
            <td>RRTP</td>
            <td>General</td>
            <td>Transaction is related to a Request to Pay.</td>
        </tr>
        <tr>
            <td>RVPM</td>
            <td>General</td>
            <td>Code used to pre-advise the account servicer of a forthcoming receive against payment instruction.</td>
        </tr>
        <tr>
            <td>SLPI</td>
            <td>General</td>
            <td>Transaction is payment of a well formatted payment slip.</td>
        </tr>
        <tr>
            <td>SPLT</td>
            <td>General</td>
            <td>Split payments. To be used when cash and security movements for a security trade settlement are instructed separately.</td>
        </tr>
        <tr>
            <td>STDY</td>
            <td>General</td>
            <td>Transaction is related to a payment of study/tuition costs.</td>
        </tr>
        <tr>
            <td>TBAN</td>
            <td>General</td>
            <td>TBA pair-off cash wire net movement</td>
        </tr>
        <tr>
            <td>TBIL</td>
            <td>General</td>
            <td>Transaction is related to a payment of telecommunications related bill.</td>
        </tr>
        <tr>
            <td>TCSC</td>
            <td>General</td>
            <td>Transaction is related to a payment associated with charges levied by a town council.</td>
        </tr>
        <tr>
            <td>TELI</td>
            <td>General</td>
            <td>Transaction is related to a payment initiated via telephone.</td>
        </tr>
        <tr>
            <td>TMPG</td>
            <td>General</td>
            <td>Cash payment resulting from a TMPG Claim</td>
        </tr>
        <tr>
            <td>TPRI</td>
            <td>General</td>
            <td>Tri-Party Repo related interest</td>
        </tr>
        <tr>
            <td>TPRP</td>
            <td>General</td>
            <td>Tri-party Repo related net gain/loss cash movement</td>
        </tr>
        <tr>
            <td>TRNC</td>
            <td>General</td>
            <td>Transaction is payment of a beneficiary prefilled payment slip where beneficiary to payer information is truncated.</td>
        </tr>
        <tr>
            <td>TRVC</td>
            <td>General</td>
            <td>Transaction is the payment of a travellers cheque</td>
        </tr>
        <tr>
            <td>WEBI</td>
            <td>General</td>
            <td>Transaction is related to a payment initiated via internet.</td>
        </tr>
        <tr>
            <td>IPAY</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately.</td>
        </tr>
        <tr>
            <td>IPCA</td>
            <td>Instant Payments</td>
            <td>Transaction in which the Return of the amount is fully returned.</td>
        </tr>
        <tr>
            <td>IPDO</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately, done for donations, with sending the address data of the payer.</td>
        </tr>
        <tr>
            <td>IPEA</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately, done in E-commerce, without sending the address data of the payer.</td>
        </tr>
        <tr>
            <td>IPEC</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately, done in E-commerce, with sending the address data of the payer.</td>
        </tr>
        <tr>
            <td>IPEW</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately, done in E-commerce.</td>
        </tr>
        <tr>
            <td>IPPS</td>
            <td>Instant Payments</td>
            <td>Transaction in which the amount is available to the payee immediately, done at POS.</td>
        </tr>
        <tr>
            <td>IPRT</td>
            <td>Instant Payments</td>
            <td>Transaction in which the Return of the amount is fully or partial returned.</td>
        </tr>
        <tr>
            <td>IPU2</td>
            <td>Instant Payments</td>
            <td>Transaction is made via an unattending vending machine by using 2-factor-authentification.</td>
        </tr>
        <tr>
            <td>IPUW</td>
            <td>Instant Payments</td>
            <td>Transaction is made via an unattending vending machine by without using 2-factor-authentification.</td>
        </tr>
        <tr>
            <td>ANNI</td>
            <td>Investment</td>
            <td>Transaction settles annuity related to credit, insurance, investments, other.n</td>
        </tr>
        <tr>
            <td>CAFI</td>
            <td>Investment</td>
            <td>Transaction is the payment of custodian account management fee where custodian bank and current account servicing bank coincide</td>
        </tr>
        <tr>
            <td>CFDI</td>
            <td>Investment</td>
            <td>Transaction is the payment of capital falling due where custodian bank and current account servicing bank coincide</td>
        </tr>
        <tr>
            <td>CMDT</td>
            <td>Investment</td>
            <td>Transaction is payment of commodities.</td>
        </tr>
        <tr>
            <td>DERI</td>
            <td>Investment</td>
            <td>Transaction is related to a derivatives transaction</td>
        </tr>
        <tr>
            <td>DIVD</td>
            <td>Investment</td>
            <td>Transaction is payment of dividends.</td>
        </tr>
        <tr>
            <td>FREX</td>
            <td>Investment</td>
            <td>Transaction is related to a foreign exchange operation.</td>
        </tr>
        <tr>
            <td>HEDG</td>
            <td>Investment</td>
            <td>Transaction is related to a hedging operation.</td>
        </tr>
        <tr>
            <td>INVS</td>
            <td>Investment</td>
            <td>Transaction is for the payment of mutual funds, investment products and shares</td>
        </tr>
        <tr>
            <td>PRME</td>
            <td>Investment</td>
            <td>Transaction is related to a precious metal operation.</td>
        </tr>
        <tr>
            <td>SAVG</td>
            <td>Investment</td>
            <td>Transfer to savings/retirement account.</td>
        </tr>
        <tr>
            <td>SECU</td>
            <td>Investment</td>
            <td>Transaction is the payment of securities.</td>
        </tr>
        <tr>
            <td>SEPI</td>
            <td>Investment</td>
            <td>Transaction is the payment of a purchase of securities where custodian bank and current account servicing bank coincide</td>
        </tr>
        <tr>
            <td>TREA</td>
            <td>Investment</td>
            <td>Transaction is related to treasury operations.</td>
        </tr>
        <tr>
            <td>UNIT</td>
            <td>Investment</td>
            <td>Transaction is purchase of Unit Trust</td>
        </tr>
        <tr>
            <td>FNET</td>
            <td>Listed Derivatives</td>
            <td>Cash associated with a netting of futures payments. Refer to CCPM codeword for netting of initial and variation margin through a CCP</td>
        </tr>
        <tr>
            <td>FUTR</td>
            <td>Listed Derivatives</td>
            <td>Cash related to futures trading activity.</td>
        </tr>
        <tr>
            <td>ANTS</td>
            <td>Medical</td>
            <td>Transaction is a payment for anesthesia services.</td>
        </tr>
        <tr>
            <td>CVCF</td>
            <td>Medical</td>
            <td>Transaction is a payment for convalescence care facility services.</td>
        </tr>
        <tr>
            <td>DMEQ</td>
            <td>Medical</td>
            <td>Transaction is a payment is for use of durable medical equipment.</td>
        </tr>
        <tr>
            <td>DNTS</td>
            <td>Medical</td>
            <td>Transaction is a payment for dental services.</td>
        </tr>
        <tr>
            <td>HLTC</td>
            <td>Medical</td>
            <td>Transaction is a payment for home health care services.</td>
        </tr>
        <tr>
            <td>HLTI</td>
            <td>Medical</td>
            <td>Transaction is a payment of health insurance.</td>
        </tr>
        <tr>
            <td>HSPC</td>
            <td>Medical</td>
            <td>Transaction is a payment for hospital care services.</td>
        </tr>
        <tr>
            <td>ICRF</td>
            <td>Medical</td>
            <td>Transaction is a payment for intermediate care facility services.</td>
        </tr>
        <tr>
            <td>LTCF</td>
            <td>Medical</td>
            <td>Transaction is a payment for long-term care facility services.</td>
        </tr>
        <tr>
            <td>MAFC</td>
            <td>Medical</td>
            <td>Transaction is contribution to medical aid fund.</td>
        </tr>
        <tr>
            <td>MARF</td>
            <td>Medical</td>
            <td>Transaction is related to a medical aid refund.</td>
        </tr>
        <tr>
            <td>MDCS</td>
            <td>Medical</td>
            <td>Transaction is a payment for medical care services.</td>
        </tr>
        <tr>
            <td>VIEW</td>
            <td>Medical</td>
            <td>Transaction is a payment for vision care services.</td>
        </tr>
        <tr>
            <td>CDEP</td>
            <td>OTC Derivatives</td>
            <td>Payment related to a credit default event</td>
        </tr>
        <tr>
            <td>SWFP</td>
            <td>OTC Derivatives</td>
            <td>Final payments for a swap contract</td>
        </tr>
        <tr>
            <td>SWPP</td>
            <td>OTC Derivatives</td>
            <td>Partial payment for a swap contract</td>
        </tr>
        <tr>
            <td>SWRS</td>
            <td>OTC Derivatives</td>
            <td>Reset payment for a swap contract</td>
        </tr>
        <tr>
            <td>SWUF</td>
            <td>OTC Derivatives</td>
            <td>Upfront payment for a swap contract</td>
        </tr>
        <tr>
            <td>ADCS</td>
            <td>Salary &amp; Benefits</td>
            <td>Payments for donation, sponsorship, advisory, intellectual and other copyright services.</td>
        </tr>
        <tr>
            <td>AEMP</td>
            <td>Salary &amp; Benefits</td>
            <td>Payment concerning active employment policy.</td>
        </tr>
        <tr>
            <td>ALLW</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is the payment of allowances.</td>
        </tr>
        <tr>
            <td>ALMY</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is the payment of alimony.</td>
        </tr>
        <tr>
            <td>BBSC</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to a payment made as incentive to encourage parents to have more children</td>
        </tr>
        <tr>
            <td>BECH</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to a payment made to assist parent/guardian to maintain child.</td>
        </tr>
        <tr>
            <td>BENE</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to a payment to a person who is unemployed/disabled.</td>
        </tr>
        <tr>
            <td>BONU</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to payment of a bonus.</td>
        </tr>
        <tr>
            <td>CCHD</td>
            <td>Salary &amp; Benefits</td>
            <td>Payments made by Government institute related to cash compensation, helplessness, disability. These payments are made by the Government institution as a social benefit in addition to regularly paid salary or pension.</td>
        </tr>
        <tr>
            <td>COMM</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is payment of commission.</td>
        </tr>
        <tr>
            <td>CSLP</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is a payment by a company to a bank for financing social loans to employees.</td>
        </tr>
        <tr>
            <td>GFRP</td>
            <td>Salary &amp; Benefits</td>
            <td>Compensation to unemployed persons during insolvency procedures.</td>
        </tr>
        <tr>
            <td>GVEA</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is payment to category A Austrian government employees.</td>
        </tr>
        <tr>
            <td>GVEB</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is payment to category B Austrian government employees.</td>
        </tr>
        <tr>
            <td>GVEC</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is payment to category C Austrian government employees.</td>
        </tr>
        <tr>
            <td>GVED</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is payment to category D Austrian government employees.</td>
        </tr>
        <tr>
            <td>GWLT</td>
            <td>Salary &amp; Benefits</td>
            <td>Payment to victims of war violence and to disabled soldiers.</td>
        </tr>
        <tr>
            <td>HREC</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is a contribution by an employer to the housing expenditures (purchase, construction, renovation) of the employees within a tax free fringe benefit system</td>
        </tr>
        <tr>
            <td>PAYR</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to the payment of payroll.</td>
        </tr>
        <tr>
            <td>PEFC</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is contribution to pension fund.</td>
        </tr>
        <tr>
            <td>PENS</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is the payment of pension.</td>
        </tr>
        <tr>
            <td>PRCP</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is related to a payment of a price.</td>
        </tr>
        <tr>
            <td>RHBS</td>
            <td>Salary &amp; Benefits</td>
            <td>Benefit for the duration of occupational rehabilitation.</td>
        </tr>
        <tr>
            <td>SALA</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is the payment of salaries.</td>
        </tr>
        <tr>
            <td>SPSP</td>
            <td>Salary &amp; Benefits</td>
            <td>Salary or pension payment for more months in one amount or a delayed payment of salaries or pensions.</td>
        </tr>
        <tr>
            <td>SSBE</td>
            <td>Salary &amp; Benefits</td>
            <td>Transaction is a social security benefit, ie payment made by a government to support individuals.</td>
        </tr>
        <tr>
            <td>LBIN</td>
            <td>Securities Lending</td>
            <td>Net payment related to a buy-in. When an investment manager is bought in on a sell trade that fails due to a failed securities lending recall, the IM may seize the underlying collateral to pay for the buy-in. Any difference between the value of the collateral and the sell proceeds would be paid or received under this code</td>
        </tr>
        <tr>
            <td>LCOL</td>
            <td>Securities Lending</td>
            <td>Free movement of cash collateral. Cash collateral paid by the borrower is done separately from the delivery of the shares at loan opening or return of collateral done separately from return of the loaned security. Note: common when the currency of the security is different the currency of the cash collateral.</td>
        </tr>
        <tr>
            <td>LFEE</td>
            <td>Securities Lending</td>
            <td>Fee payments, other than rebates, for securities lending. Includes (a) exclusive fees; (b) transaction fees; (c) custodian fees; (d) minimum balance fees</td>
        </tr>
        <tr>
            <td>LMEQ</td>
            <td>Securities Lending</td>
            <td>Cash collateral payments resulting from the marked-to-market of a portfolio of loaned equity securities</td>
        </tr>
        <tr>
            <td>LMFI</td>
            <td>Securities Lending</td>
            <td>Cash collateral payments resulting from the marked-to-market of a portfolio of loaned fixed income securities</td>
        </tr>
        <tr>
            <td>LMRK</td>
            <td>Securities Lending</td>
            <td>Cash collateral payments resulting from the marked-to-market of a portfolio of loaned securities where the instrument types are not specified</td>
        </tr>
        <tr>
            <td>LREB</td>
            <td>Securities Lending</td>
            <td>Securities lending rebate payments</td>
        </tr>
        <tr>
            <td>LREV</td>
            <td>Securities Lending</td>
            <td>Revenue payments made by the lending agent to the client</td>
        </tr>
        <tr>
            <td>LSFL</td>
            <td>Securities Lending</td>
            <td>Payments made by a borrower to a lending agent to satisfy claims made by the investment manager related to sell fails from late loan recall deliveries</td>
        </tr>
        <tr>
            <td>ESTX</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of estate tax.</td>
        </tr>
        <tr>
            <td>FWLV</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of Foreign Worker Levy</td>
        </tr>
        <tr>
            <td>GSTX</td>
            <td>Tax</td>
            <td>Transaction is the payment of Goods &amp; Services Tax</td>
        </tr>
        <tr>
            <td>HSTX</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of housing tax.</td>
        </tr>
        <tr>
            <td>INTX</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of income tax.</td>
        </tr>
        <tr>
            <td>NITX</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of net income tax.</td>
        </tr>
        <tr>
            <td>PTXP</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of property tax.</td>
        </tr>
        <tr>
            <td>RDTX</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of road tax.</td>
        </tr>
        <tr>
            <td>TAXS</td>
            <td>Tax</td>
            <td>Transaction is the payment of taxes.</td>
        </tr>
        <tr>
            <td>VATX</td>
            <td>Tax</td>
            <td>Transaction is the payment of value added tax.</td>
        </tr>
        <tr>
            <td>WHLD</td>
            <td>Tax</td>
            <td>Transaction is related to a payment of withholding tax.</td>
        </tr>
        <tr>
            <td>TAXR</td>
            <td>Tax</td>
            <td>Transaction is the refund of a tax payment or obligation.</td>
        </tr>
        <tr>
            <td>B112</td>
            <td>Trailer Fee</td>
            <td>US mutual fund trailer fee (12b-1) payment</td>
        </tr>
        <tr>
            <td>BR12</td>
            <td>Trailer Fee</td>
            <td>US mutual fund trailer fee (12b-1) rebate payment</td>
        </tr>
        <tr>
            <td>TLRF</td>
            <td>Trailer Fee</td>
            <td>Any non-US mutual fund trailer fee (retrocession) payment (use ISIN to determine onshore versus offshore designation)</td>
        </tr>
        <tr>
            <td>TLRR</td>
            <td>Trailer Fee</td>
            <td>Any non-US mutual fund trailer fee (retrocession) rebate payment (use ISIN to determine onshore versus offshore designation)</td>
        </tr>
        <tr>
            <td>AIRB</td>
            <td>Transport</td>
            <td>Transaction is a payment for air transport related business.</td>
        </tr>
        <tr>
            <td>BUSB</td>
            <td>Transport</td>
            <td>Transaction is a payment for bus transport related business.</td>
        </tr>
        <tr>
            <td>FERB</td>
            <td>Transport</td>
            <td>Transaction is a payment for ferry related business.</td>
        </tr>
        <tr>
            <td>RLWY</td>
            <td>Transport</td>
            <td>Transaction is a payment for railway transport related business.</td>
        </tr>
        <tr>
            <td>TRPT</td>
            <td>Transport</td>
            <td>Transaction is for the payment to top-up pre-paid card and electronic road pricing for the purpose of transportation</td>
        </tr>
        <tr>
            <td>CBTV</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of cable TV bill.</td>
        </tr>
        <tr>
            <td>ELEC</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of electricity bill.</td>
        </tr>
        <tr>
            <td>ENRG</td>
            <td>Utilities</td>
            <td>Transaction is related to a utility operation.</td>
        </tr>
        <tr>
            <td>GASB</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of gas bill.</td>
        </tr>
        <tr>
            <td>NWCH</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of network charges.</td>
        </tr>
        <tr>
            <td>NWCM</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of network communication.</td>
        </tr>
        <tr>
            <td>OTLC</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of other telecom related bill.</td>
        </tr>
        <tr>
            <td>PHON</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of telephone bill.</td>
        </tr>
        <tr>
            <td>UBIL</td>
            <td>Utilities</td>
            <td>Transaction is for the payment to common utility provider that provide gas, water and/or electricity.</td>
        </tr>
        <tr>
            <td>WTER</td>
            <td>Utilities</td>
            <td>Transaction is related to a payment of water bill.</td>
        </tr>
    </tbody>
</table>
