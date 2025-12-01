Let start quick guide to running on your local machine.

# Table of Contents
<ul>
  <li><a href="#initialize">Install prerequisite</a></li>
  <li><a href="#initialize">Initialize</a></li>
</ul>

# Install prerequisite
Jabberwork template using PostgreSQL and Redis to run it. If you have this on your local machine you can skip to next action.
We have prepare a dockerfile to run it.
1. [Go 1.24.2](https://go.dev/doc/install) 
2. [Docker](https://www.docker.com/get-started/)

# Initialize
Have you use this template on your own repository.
After that, we need to adjust the depedencies and name. We have provide script that help you to replace all of them by execute the command below.

```
make init
```

And after that, there will be 2 questions.

1. Ask the project name, the value should be your repository.
2. Ask the name of your service, this value will represent your service name.

<img width="614" height="42" alt="Screenshot 2025-10-16 at 23 24 00" src="https://github.com/user-attachments/assets/a2e4fb0b-78dc-4632-a990-254af9501f50" />

After that, the script will running.

<img width="608" height="81" alt="Screenshot 2025-10-16 at 23 27 05" src="https://github.com/user-attachments/assets/e11aadc2-807d-4b4b-9c08-568f7b9fd253" />

You need to check the changes and commit as initial commit after success.


