Clone repo into your home directory
```bash
$ git clone https://github.com/sussexstudent/website.git
```

Inside the _website_ directory run the following command to install all dependencies defined in a `package.json` file
```bash
$ yarn
``` 

Inside the same directory run the following command to generate permissions and fragment types
```bash
$ yarn setup
``` 

Go to website/packages/website directory and run the following command to see and work with the sussexstudent.com locally
```bash
$ yarn serve
``` 

Woo! Have a gander at `http://localhost:3002` and start coding!