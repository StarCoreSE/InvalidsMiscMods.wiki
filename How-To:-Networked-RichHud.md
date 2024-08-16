# HEY NERD.

This guide will walk you through the basics of setting up a network synced RichHud display.

## Prerequsites
1. Decent knowledge of Space Engineers modding.
1. Empty modscript project
If you are missing these, please check out [Digi's excellent modscripting guide](https://github.com/THDigi/SE-ModScript-Examples/wiki/Quick-Intro-to-Space-Engineers-Modding) and come back here when you feel ready.

## Networking
_Note: In this guide, we will only be covering "manual" networking. This is not the ideal situation for a MySync, as there is nothing useful to attach it to._

### Setup

Create a Networking folder under your mod's root script folder and add a NetworkController class. In the NetworkController class, add the following scaffold code:
```cs
public class NetworkController
{
    public readonly ushort NetworkId;

    public NetworkController(ushort networkId)
    {
        NetworkId = networkId;
        MyAPIGateway.Multiplayer.RegisterSecureMessageHandler(NetworkId, OnReceive);
    }

    /// <summary>
    /// Sends a packet directly to the server.
    /// </summary>
    /// <param name="packet">The packet to be sent</param>
    public void SendToServer(PacketBase packet)
    {

    }

    /// <summary>
    /// Sends a packet to all clients.
    /// </summary>
    /// <param name="packet"></param>
    public void SendToEveryone(PacketBase packet)
    {

    }

    /// <summary>
    /// Sends a packet to a single client.
    /// </summary>
    /// <param name="recipientSteamId"></param>
    /// <param name="packet"></param>
    public void SendToClient(ulong recipientSteamId, PacketBase packet)
    {

    }

    private void OnReceive(ushort handlerId, byte[] packet, ulong senderSteamId, bool fromServer)
    {

    }
}
```
This will be our primary networking class. The PacketBase class will be added next.

Next, create a PacketBase class in the same folder. Put the following scaffold code in it:
```cs
/// <summary>
/// Base class for all NetworkController packets.
/// </summary>
[ProtoContract(UseProtoMembersOnly = true)]
public abstract class PacketBase
{
    /// <summary>
    /// Triggered when the packet is received.
    /// </summary>
    public abstract void OnReceive(long senderSteamId);
}

```
This class will act as a standard packet and makes our lives a lot easier. The ProtoContract tag will be explained later.

### Methods

Switch back to the NetworkController class; we're going to start filling in the methods we created earlier.
Keen has a handful of nice networking utilities, but the one we're focusing on today can be found in `MyAPIGateway.Multiplayer.SendMessageToServer` - `SendMessageToServer`, `SendMessageTo`, and `SendMessageToOthers`. All of these take a `ushort` Network ID and a `byte[]` data (with SendMessageTo also accepting a `long` RecipientSteamId).

### A Brief Intro to ProtoBuf

