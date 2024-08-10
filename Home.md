# Windows Kernel Rootkit in Rust (shadow-rs) 🦀

This wiki is a complete guide to the shadow-rs project, explaining how to execute the CLI commands needed to interact with the driver via the client. It details each available command, describing its function, how it should be used, and how it interacts with the driver in your project. The aim is to guide the user to use the commands correctly in order to maximize efficiency and ensure correct communication between the client and the driver.

Here are the options it currently supports:
```
PS C:\Users\Administrator> .\client.exe --help
Client Shadow

Usage: client.exe <COMMAND>

Commands:
  process    Operations related to processes
  thread     Operations related to threads
  driver     Operations related to drivers
  dse        Operations related to DSE (Driver Signature Enforcement)
  keylogger  Operations related to Keylogger
  registry   Operations related to Registry
  module     Operations related to Module
  callback   Operations related to Callback
  injection  Operations related to Injection
  help       Print this message or the help of the given subcommand(s)

Options:
  -h, --help  Print help
```