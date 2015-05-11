Transaction is Persistent record with following field:

    account_number: # string,
    type: # "credit" or "debet",
    amount: # int number of eurocents,
    description: # string, transaction description
    reference: {
      vs: # string,
      ss: # string,
      ks: # string,
    },
    message: # message supplied by payer.