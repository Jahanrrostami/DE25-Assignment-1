# DE25-Assignment-1

SQL Server-ETL för en månads lånevinst. Skriptet skapar databasen `Assignment1`, läser `CarInformation_yyyymm` och skriver `LoanProfitEstimates_yyyymm`.

Kör filen i SSMS mot en lokal SQL Server. Den skapar också ett SQL Server Agent-jobb, `ETL_LoanProfitEstimates`, som kör proceduren den första varje månad klockan 07:00.

Proceduren `dbo.usp_LoadLoanProfitEstimates`:

- läser månadens tabell, eller den månad du skickar in som `YYYYMM`
- använder månadens basränta, och närmast föregående ränta om den saknas
- mappar energiklass, även värden som `el` och `bensin`
- avvisar rader med saknat pris, okänd klass, okänd risk eller dubblett av `RecordID`, och loggar orsaken i `ETL_Log`
- räknar slutränta, månadskostnad, avskrivning och `EstimatedProfit`

Formeln är kontrollerad mot exempelraden EcoCar X1 i maj 2025: `35000 * 11.70 / 100 - 3500 = 595`.

Det här är en skoluppgift i datafångst. Jag driftar den inte mot en bank.
