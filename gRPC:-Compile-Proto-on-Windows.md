The official gRPC tutorial can be found here:
https://grpc.io/docs/quickstart/csharp.html   
_Note: the steps created for this wiki follow the gRPC documentation found at the URL listed above._    
_DO NOT copy the commands from the documentation tutorial because they are actually for Linux and inconsistently write directories (i.e. the documentation uses a / but Windows uses \ between directories)_

# Instructions for compiling .proto files from a Windows PC using Command Prompt   

## Create your .proto file
In the text editor of your choice, write the code for your .proto file
* .proto is a stub-like file   
* in this example, I have saved the .proto file as `test.proto`   
   
In the directory of your choice, save your .proto file   
   
   
## Generate gRPC code
### Obtaining the Grpc.Tools NuGet package
In your Command Prompt:
Set variables
> set temp_dir=packages\Grpc.Tools.1.9.x\tmp   
set curl_url=https://www.nuget.org/api/v2/package/Grpc.Tools/

Check that your variables were set   
> echo %temp_dir%   
echo %curl_url%   

Make your temp_dir and cd into it:
> mkdir %temp_dir% && cd %temp_dir%   

Assuming you don't cURL (skip if you do!):   
1. Go to: https://curl.haxx.se/download.html   
2. Scroll to the bottom at Win64 - Generic and download the zip binary file:   
`Win64 x86_64 zip	`7.58.0`	binary	SSL	SSH	Marc Hörsken	2.01 MB`
3. In your File Explorer Window where the file was downloaded:
   * extract all files (ok to extract in place, but don't put in your project directory!)   
   * Go to `src`
   * Copy `curl` (it is actually curl.exe)   
   * Navigate back to the temp_dir location   
   * Paste the `curl`   

Next, in your Command Prompt cURL the gRPC.Tools into this temp_dir directory:   
> _//verify the curl.exe is in this directory with `dir`_   
curl.exe -L %curl_url% --insecure --output tmp.zip   
   
Go back to the File Explorer where the tmp.zip folder was just created:   
_//you can do this in the Command Prompt if you choose; I thought just doing it in the File Explorer would be faster than having to look up the needed commands_  
* extract all files from `tmp.zip`   
* go into `tmp/tools` & copy `tools` directory  
* go back to the `/Grpc.Tools.1.9.x` directory and paste the `tools` here
* If you go back to the `packages` directory, you should be able to navigate this path: `packages\Grpc.Tools.1.9.x\tools\windows_x86`
* Now, go back to where the tmp directory is and delete the `zip` and `tmp` folders  
   * its ok to delete the curl.exe because you have the original copy extracted somewhere else! 

### Commands to generate the gRPC code
To run the command as shown below, you need to go back to the directory with your .proto file   
Create a new directory that will store the gRPC compiler:   
> cd ..\\..   
mkdir `TestGrpc`   _//The name of this directory will become the name of the class for your Client/Server .cs files_

Run the following command in your Windows Command Prompt:
>    _//replace [`TestGrpc`] with your directory name made above & [`test`] with your .proto filename_
packages\Grpc.Tools.1.9.x\tools\windows_x86\protoc.exe -I. --csharp_out [`TestGrpc`] --grpc_out [`TestGrpc`] [`test`].proto --plugin=protoc-gen-grpc=packages\Grpc.Tools.1.9.x\tools\windows_x86\grpc_csharp_plugin.exe   

* if you choose to run the command below from the current directory **without going back** to the directory with your .proto file, then this _should_ be the command to run:   
>  packages\Grpc.Tools.1.9.x\tools\windows_x86\protoc.exe -I..\\.. --csharp_out [`TestGrpc`] --grpc_out [TestGrpc] ..\\..[`test`].proto --plugin=protoc-gen-grpc=packages\Grpc.Tools.1.9.x\tools\windows_x86\grpc_csharp_plugin.exe