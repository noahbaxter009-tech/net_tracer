# Net Tracer

Net Tracer is a Windows desktop utility for inspecting and testing your own local network. It combines basic LAN diagnostics with a restricted local traffic test and reporting tools.

> **Status:** This README reflects the features described for the project. Confirm the current source code before publishing claims about features, limits, or compatibility.

## Features

- **LAN Diagnostics:** Check an IPv4 address, measure response latency, and report packet loss using a small number of ping requests.
- **Local Load Test:** Generate real HTTP traffic against the local machine (`127.0.0.1`) and display transfer and throughput measurements.
- **Live test controls:** Start and stop a test, view counters, and export a test report.
- **Windows packaging:** A batch build script can package the Python application as a Windows executable using PyInstaller.
- **Branding:** Supports the Net Tracer PNG logo and Windows ICO application icon.

## Safety and scope

Use Net Tracer only on devices and networks you own or are explicitly authorized to test.

The described Local Load Test is restricted to loopback (`127.0.0.1`), with a maximum of 8 MB of test data and a maximum duration of 10 seconds. LAN Diagnostics is intended for basic connectivity checks, not traffic flooding. Do not use the application to disrupt networks, overwhelm devices, or access credentials.

A successful ping does not prove that a device is secure or that every service on it is reachable. Some devices and networks block ping requests.

## Requirements

- Windows 10 or newer (confirm against the version you build and test)
- Python 3.10 or newer for running from source
- The packages listed in `requirements.txt`

A built executable may run without Python installed, but it must be built and tested for the target Windows environment.

## Run from source

1. Download or clone this repository.
2. Open PowerShell in the project folder.
3. Install the dependencies:

   ```powershell
   py -m pip install -r requirements.txt
   ```

4. Launch the application:

   ```powershell
   pyw .\net_tracer.pyw
   ```

If `pyw` is unavailable, try:

```powershell
py .\net_tracer.pyw
```

The source filename must match the file in your repository.

## Build the Windows executable

1. Install Python and make sure the Python launcher (`py`) is available.
2. Extract or clone the repository to a local folder.
3. Run `build_exe.bat`.
4. When the build completes, look for the executable in `dist\`.

Build scripts and PyInstaller options can vary by project version. Review `build_exe.bat` before running it.

## Troubleshooting

### Windows says it cannot access the specified device, path, or file

- Confirm that the file exists and that you are launching the intended executable.
- Copy the executable to a normal folder such as a folder under `Downloads` or `Desktop`, then try again.
- Check **Windows Security → Virus & threat protection → Protection history** to see whether Microsoft Defender blocked or quarantined it.
- Check the file's Properties and confirm that your Windows account has permission to read and run it.
- If Defender flags the file, do not disable protection or bypass the warning. Verify the build source and investigate the detection.

### The application does not open

- Try launching the Python source from PowerShell so any error message is visible:

  ```powershell
  py .\net_tracer.pyw
  ```

- Confirm that dependencies installed successfully.
- Rebuild the executable from a clean checkout if the packaged build is incomplete.

### A LAN device does not respond

- Check that the IP address is correct and that both devices are connected to the expected network.
- The target device or network may block ping/ICMP traffic. A failed ping is not conclusive evidence that the device is offline.

## Repository layout

The following is a suggested layout; filenames may differ in your current checkout.

```text
NetTracer/
├── net_tracer.pyw
├── README.md
├── .gitignore
├── requirements.txt
├── build_exe.bat
├── assets/
│   ├── logo.png
│   └── logo.ico
└── tests/
```

## Reports and privacy

Review exported reports before sharing them. Network reports may contain local IP addresses, device names, timestamps, and performance information.

## Contributing

Bug reports and improvements are welcome. Include your Windows version, Python version (if running from source), the steps to reproduce the issue, and any relevant error message. Remove private network details before posting logs publicly.

## License

No license is specified here. Add a `LICENSE` file before granting others permission to reuse, modify, or distribute this project.
