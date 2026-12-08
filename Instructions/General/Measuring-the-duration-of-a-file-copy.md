# Measuring the duration of a file copy

## PowerShell

1. Open **Terminal**.
1. Copy the files while measuring the duration.

    ````powershell
    $source = '' # Between the quotes insert the UNC path of the source folder
    $destination = '' # Between the quotes insert the path of the destination folder

    Measure-Command -Expression {
        Copy-Item -Path $source -Destination $destination -Recurse -Force
    }
    ````

1. Take a note of the duration.

## References

[Measure-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/measure-command)
