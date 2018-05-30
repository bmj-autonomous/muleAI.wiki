The following commands are exposed in `donkeycar.management.base:execute_from_command_line()`

The exposed args are all subclassed from `BaseCommand`. 



## Setup option: entry_points
From SO: The most popular kind of entry point is the "console_script" entry point, which points to a function that you want made available as a command-line tool to whoever installs your package. 

In this case, the function `execute_from_command_line()` is exposed to CLI by calling `donkey` with a command. (This links into the base.py?). 

~~~
~$ which donkey
/home/batman/anaconda3/bin/donkey
~~~





~~~
    commands = {
            'createcar': CreateCar,
            'findcar': FindCar,
            'calibrate': CalibrateCar,
            'tubclean': TubManager,
            'tubhist': ShowHistogram,
            'tubplot': ShowPredictionPlots,
            'tubcheck': TubCheck,
            'makemovie': MakeMovie,
            'sim': Sim,
                }

~~~
## findcar=FindCar
No args. 
Run: 

~~~
        print('Looking up your computer IP address...')
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        s.connect(("8.8.8.8",80))
        ip = s.getsockname()[0] 
        print('Your IP address: %s ' %s.getsockname()[0])
        s.close()
        
        print("Finding your car's IP address...")
        cmd = "sudo nmap -sP " + ip + "/24 | awk '/^Nmap/{ip=$NF}/B8:27:EB/{print ip}'"
        print("Your car's ip address is:" )
        os.system(cmd)
~~~
## createcar=CreateCar

~~~
        parser = argparse.ArgumentParser(prog='createcar', usage='%(prog)s [options]')
        parser.add_argument('--path', default=None, help='path where to create car folder')
        parser.add_argument('--template', default=None, help='name of car template to use')
        parser.add_argument('--overwrite', action='store_true', help='should replace existing files')
~~~


## NOT EXPOSED: ShowHistogram
Produce a histogram of record type frequency in the given tub

## NOT EXPOSED: ShowPredictionPlots
Plot model predictions for angle and throttle against data from tubs.

