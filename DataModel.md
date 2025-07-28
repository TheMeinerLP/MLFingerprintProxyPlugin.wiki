# Data model for ML model
|Packet ID|Direction|Client Protocol Version|Packet Length|RawBytes(Payload)|_Client Brand_|
|---------------------|---------|-----------------------|-------------|-----------------|------------|
| Normal Minecraft IDs| Ingoing / Outgoing | ProtocolID like 722 | Packet Payload Length | Raw Payload load without metadata | _**model label**_ |

# Data model for storage
|Packet ID|Direction|Client Protocol Version|Packet Length|RawBytes(Payload)|Player UUID|_Client Brand_|
|---------|---------|-----------------------|-------------|-----------------|-----------|------------|
| Normal Minecraft IDs| Ingoing / Outgoing | ProtocolID like 722 | Packet Payload Length | Raw Payload load without metadata | Player UUID to separated data | _**model label**_ |