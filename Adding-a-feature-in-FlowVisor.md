# How to add a feature in the FlowVisor CLI

There are several files to edit in order to do that.
We will start from the CLI and go up to the actual code of the feature.

CLI commands are handled by fvctl-json.py
Suppose the feature is named myfeat

You define pa_myfeat which is the function called by fvctl to describe the syntax.
In this example, myfeat requires the argument slicename.

> def pa_myfeat(args, cmd):
>     usage = "%s <slicename>" % USAGE.format(cmd)
>     (sdesc, ldesc) = DESCS[cmd]
>     parser = OptionParser(usage=usage, description=ldesc)
>     return parser.parse_args(args)

The function do_myfeat is the call to the function.
The variable req stores the parameters necessary for the function.
In connect, the myfeat parameter is the name to be called in the cli (e.g. fvctl myfeat sname).

> def do_myfeat(gopts, opts, args):
>     if len(args) != 1:
>         print "list-slice-health : Please specify the slice name"
>         sys.exit()
>     passwd = getPassword(gopts)
>     req = { "slice-name" : args[0]}
>     ret = connect(gopts, "myfeat", passwd, data=req)
>     print json.dumps(ret, sort_keys=True, indent = 2)