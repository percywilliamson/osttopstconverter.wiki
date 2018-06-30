
Planning to move a mailbox in your exchange server from one administrative group to another? The outlook profile associated with the mailbox is unlikely to work properly. There is a nifty tool that can possibly fix this issue known as Exchange Profile Update (ExProfre.exe).However the tool does not always guarentee results espeacially in instances where synchronisation issues remain a key bottleneck. In most such cases a conversion of Offline storage table (OST) file could be necessary in order to address the issue once and for all. 

Some commong synchronisation scenarios that could occurr are as follows;

-The outlook program has encountered synchronisation problems

-MS Outlook security settings failed to synchronise

-synchronisation log mentions one or more sync errors 

-All Public folder sections aren't synced properly

Upon examining the exchange server logs in such a scenario one may find the follwoing 

05:13:32 [80070057-501-80070057-550]
05:13:32 The client operation failed.


This is caused by outlook being unable to locate the public folders as moving from one administrative group to another has resulted in changes in entryid values.

**Solution**

A neat way to troubleshoot this problem would be to convert OST to PST and then create a fresh Outlook profile to link the PST mailboxes to.

[![OST to PST](https://www.edbmails.com/images/ost_trialaccount.jpg)](https://www.edbmails.com/pages/download-edb-to-pst-edb-to-office-365-edb-to-live-exchange-migrator.html)

However the most important factor that will determine how successfully you'll be able to resolve this issue is dependant the method you adopt for OST to PST Conversion. This is why I'd reccomend that you try out a tried and tested **[OST to PST Converter](https://www.edbmails.com/pages/download-edb-to-pst-edb-to-office-365-edb-to-live-exchange-migrator.html)** like EdbMails.

The **[OST to PST](https://www.edbmails.com/pages/download-edb-to-pst-edb-to-office-365-edb-to-live-exchange-migrator.html)** tool from EdbMails is driven by advanced algorithms that can repair and recover the contents of you Outlook database file OST in no time. You can even view the contents for OST inside the intuitive user interface that is a part and parcel of EdbMails. To download the Free OST to PST converter trial version of EdbMails please visit : 