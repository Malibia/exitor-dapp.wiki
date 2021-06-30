### INTEGRATING WITH ALGORAND
__Approaches In Mind__:

- Adding Asset Parameters into the Createasset API, and then once the user fills the form, it triggers and asset creation process on the backend via a transaction(MakeAssetCreationTxn), and sign transaction. All this happens in Go
- Only Trigger all transactions from the browser through AlgoSigner. This means we write JS scripts that are triggered based on Button interactions on the UI