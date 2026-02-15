# PowerShell

## Description

Ce dossier contient des commandes et astuces pour PowerShell, documentées en français et en anglais.

This folder contains commands and tips for PowerShell, documented in both French and English.

## Exemple / Example

### Commande : `(Get-PSReadLineOption).HistorySavePath`

- **Français** :
  - Description : Chemin où l'historique des commandes est sauvegardé.
  - Exemple :
    ```powershell
    (Get-PSReadLineOption).HistorySavePath
    ```

- **English** :
  - Description: Path where the command history is saved.
  - Example:
    ```powershell
    (Get-PSReadLineOption).HistorySavePath
    ```

### Commande : `Test-Connection -ComputerName google.com`

- **Français** :
  - Description : Vérifie la connectivité réseau avec un ordinateur distant.
  - Exemple :
    ```powershell
    Test-Connection -ComputerName google.com
    ```

- **English** :
  - Description: Tests network connectivity to a remote computer.
  - Example:
    ```powershell
    Test-Connection -ComputerName google.com
    ```

### Commande : `Get-Process | Sort-Object -Property CPU -Descending`

- **Français** :
  - Description : Liste les processus en cours, triés par utilisation CPU.
  - Exemple :
    ```powershell
    Get-Process | Sort-Object -Property CPU -Descending
    ```

- **English** :
  - Description: Lists running processes sorted by CPU usage.
  - Example:
    ```powershell
    Get-Process | Sort-Object -Property CPU -Descending
    ```