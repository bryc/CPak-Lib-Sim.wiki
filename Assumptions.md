In the context of a real (or emulated) Controller Pak environment, we can make some assumptions that cannot be made in the MPKEdit app.

Namely, **a Controller Pak is either inserted or it is not**. And there is only one valid data configuration of a Controller Pak.

This means that we do not need to rigorously parse the data to verify that the file is a Controller Pak file. We can go straight into checking the integrity of the file system.