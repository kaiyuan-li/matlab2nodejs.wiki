matlab side:
>> host='localhost';
>> port=5000;
>> s = server(host, port);
>> s.receive();
>> s.send('This is MatLab');
>> s.send('This is MatLab');

This is NodeJS
This is NodeJS
This is NodeJS


NodeJS side:
> client = require('./client');
> host='localhost';
> port=5000;
> c = new client(host, port);
> c.receive();

This is MatLab
This is MatLab

> c.send('This is NodeJS\n');
> c.send('This is NodeJS\n');
> c.send('This is NodeJS\n');

