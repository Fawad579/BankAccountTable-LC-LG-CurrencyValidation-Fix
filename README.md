# BankAccountTable-LC-LG-CurrencyValidation-Fix
Fix for D365FO/AX BankAccountTable.validateWrite: the LC/LG currency conflict error blocked saving any change to a bank account with active Letters of Credit or Guarantee. The check now fires only when the currency code actually changes.
