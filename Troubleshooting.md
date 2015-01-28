Here is common list of troubleshooting if you encountering errors.

### Console application won't start
For example if you can't load node socket service using

`app/console nodesocket start` 

and returns error such as:

`  [Symfony\Component\Debug\Exception\ContextErrorException]                                                         
  Warning: file_put_contents(myproject/app/cache/runtime_node/): failed to open stream: Is a  
   directory      `

than you need to setup properly configuration or is not activate in `app/console.yml` configuration. This example of configuration is on [Step 3](https://github.com/reactorcoder/symfony2-nodesocket#step-3-cache-and-logs-files) documentation.