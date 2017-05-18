# Message :

The Network Messages are strucured with Json and the single args can easily add and read from the Message with a Type.

### Create Message :

```
Message msg = Message.Create("PacketType");
msg.Add("Type", arg);
```

### Read Message :

```
float Type = msg.GetFloat("Type");
```

### Send Message :

Serverside:

`player.Send(msg);`

or Clientside :

`client.Send(msg);`