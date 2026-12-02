# 06 — Macros & VBA (Beginner-Friendly)

## Concept Summary

A macro is a recorded sequence of Excel actions that can be replayed with one click — ideal for repetitive reporting steps (format a fresh export the same way every week). Macros are stored as **VBA** (Visual Basic for Applications) code, which you can view and edit in the VBA editor (**Alt + F11**). Files with macros must be saved as **.xlsm**.

Safety note: only run macros from files you trust — macros can execute arbitrary code.

## Recording a Macro

1. **View → Macros → Record Macro** (or Developer tab → Record Macro).
2. Name it, optionally assign a shortcut key.
3. Perform the actions (formatting, sorting, adding headers…).
4. **Stop Recording**. Replay any time via **Macros → Run**.

Tip: turn on **Use Relative References** if the macro should act relative to the selected cell instead of fixed addresses.

## Worked Example — a Simple VBA Sub

This macro formats the header row of the active sheet and auto-fits the columns:

```vba
Sub FormatReport()
    ' Bold white text on a dark fill for the header row
    With Range("A1:H1")
        .Font.Bold = True
        .Font.Color = RGB(255, 255, 255)
        .Interior.Color = RGB(31, 78, 120)
    End With
    ' Auto-fit all columns
    Columns("A:H").AutoFit
End Sub
```

Another everyday pattern — loop over rows and highlight bulk orders (Units in column F ≥ 10):

```vba
Sub HighlightBulk()
    Dim r As Long
    For r = 2 To 31
        If Cells(r, 6).Value >= 10 Then
            Cells(r, 6).Interior.Color = RGB(255, 235, 156)
        End If
    Next r
End Sub
```

## Practice Task

Using [`../practice/sales_data.csv`](../practice/sales_data.csv): record a macro that sorts the data by OrderDate, bolds the header row, and auto-fits the columns. Then open the VBA editor, read the recorded code, and add a comment line explaining each block.
