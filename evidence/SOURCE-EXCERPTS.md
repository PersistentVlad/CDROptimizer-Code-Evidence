# Selected Source Excerpts

The excerpts below are transcribed from the supplied `WS(1).zip` source archive. Paths and line numbers refer to the files inside that archive. They are intentionally limited to small sections that demonstrate relevant implementation patterns; the full proprietary source is not republished here.

## 1. Parallel CDR line processing

**File:** `WS/WS.CDR/Parser.cs`, lines 66–78

```csharp
int NumOfCores = Environment.ProcessorCount - 1;
do
{
    i--;
    using (StringReader reader = new StringReader(tmpFiles[i].Item2))
    {
        foreach (string line in new LineReader(() => reader).Skip(1).AsParallel().WithDegreeOfParallelism(NumOfCores))
        {
            string[] cleanedLine = GetCleanedLine(line.ToString());
```

This demonstrates PLINQ-based parallel processing of parsed input lines, with a configured degree of parallelism derived from the machine's processor count.

## 2. Source-specific transformation to a common record shape

**File:** `WS/WS.CDR/Parser.cs`, lines 232–268

```csharp
static private Tuple<string, DateTime, int, string> GetCleanedArgs(string fileMask, string[] args)
{
    switch (fileMask)
    {
        case "main_cdr":
        case "ucdr":
        case "c1_cdr":
        case "c2_cdr":
        case "urc1":
        case "urc2":
            return new Tuple<string, DateTime, int, string>(
                GetCleanedNumber(fileMask, args[0]),
                GetCleanedDateTime(fileMask, args[2], args[3]),
                GetCleanedDuration(args[1]), args[4]);
        case "amer_cdr":
            return new Tuple<string, DateTime, int, string>(
                GetCleanedNumber(fileMask, args[0]),
                GetCleanedDateTime(fileMask, args[1], args[2] + " " + args[3]),
                GetCleanedDuration(args[4]), "16");
    }
```

This demonstrates source-dependent field mapping into a shared representation: phone number, timestamp, duration and call-result code.

## 3. ASR and ACD calculations

**File:** `WS/WS.CDR/Phone.cs`, methods `CalcASR` and `CalcACD` (approximately lines 291–366)

```csharp
AttemptsTotalCount = tmpAttemptsTotalCount;
AttemptsCount = tmpAttemptsCount;
ASR = Base.ASR(tmpOkAttemptsCount, tmpAttemptsCount);
```

```csharp
Duration = tmpDuration;
ACD = Base.ACD(tmpDuration, tmpOkAttemptsCount);
```

The methods filter attempts by a requested date interval and successful/short-call conditions before calculating the metrics.

## 4. Dial-peer optimization

**File:** `WS/WS.CDR/Managers/OptimalDialpeerManager.cs`, lines 30–42 and 84–85

```csharp
public void OptimizeByOperator(string filename, OperatorType operatorType)
{
    List<Tuple<string, Phone>> resDialpeer = new List<Tuple<string, Phone>>();
    List<Tuple<string, Phone, int, int, string>> resIntersect = new List<Tuple<string, Phone, int, int, string>>();
    foreach (Dialpeer dialpeer in PhoneBook.Instance.CurrentDialpeers.GetDialpeerListByOperator(operatorType))
    {
        List<Phone> tmpDialpeerPhones = PhoneBook.Instance.GetMERAPhoneListByDialpeer(dialpeer.Name);
        tmpDialpeerPhones = tmpDialpeerPhones.OrderByDescending(x => x.Duration).ToList();
```

```csharp
resIntersect = resIntersect.OrderByDescending(x => x.Item2.Duration).ToList();
```

The implementation orders candidates by duration, analyzes intersections and generates an optimized report. This supports describing the module as rule-based dial-peer optimization; it does not establish an ML-based optimizer.

## 5. Operator-specific automated grouping

**File:** `WS/WS.CDR/Automation/AutoManager.cs`, lines 35–66

```csharp
public void Manage()
{
    Manage(OperatorType.KS);
    Manage(OperatorType.LIFE);
    Manage(OperatorType.CITY);
    Manage(OperatorType.MTS);
}

private void Manage(OperatorType currentOperator)
{
    ExecuteMarkNumber(currentOperator);

    foreach (Dialpeer oneDialpeer in PhoneBook.Instance.CurrentDialpeers.DialpeerList.Where(x => x.GetOperator().Equals(currentOperator)))
    {
        switch (currentOperator)
        {
            case OperatorType.CITY:
                newCITYDialpeers.AddDialpeer(BuildCITYDialpeers(oneDialpeer));
                break;
            case OperatorType.KS:
                newKSDialpeers.AddDialpeer(BuildKSDialpeers(oneDialpeer));
                break;
            // additional operator-specific branches follow
        }
    }
}
```

This demonstrates operator-specific automation and generation of new dial-peer groupings. The developer's account supplies the additional operational context that the generated output was reviewed and applied semi-automatically under human supervision.
