Welcome to the symvar wiki!

Just as a sort of placeholder, I'd like to make some notes about this symvar repository.  There's a README (maybe the only file), but it's years old, I haven't read it recently, and maybe I look at things differently now.

When I was first using symvars, I went to the internet and to the library to look into the nature and characteristics of symbolic variables or symlinks.  I found that symlinks weren't even present in old unix versions, and maybe showed up in BSD or something.  Long story short, I found that the value of symlinks is not interpreted in any way by the operating system, and there are really no invalid values.  The conventional use, of course, is to be able to link to a file via a separate inode from the file.  The connection is purely textual, so the symlink value must correctly refer to an existing file for the symlink to resolve.

But the converse is also true: non-resolving values are fine, and should cause no harm to the OS.  Some utilities exist to 'clean up' non-resolving symlinks -- these would probably kill my symvar scheme, so I don't invoke them.

So the basic idea is to treat a symvar, a symbolic link, as an accessible place to put values.  These are pretty much directly relatable to regular scalar variables in most computer languages, since they have two parts: a name and a value.

While any value should be OK to use in such a scheme, I've adopted a convention that the value begins with '=' for any symvar that is to be valid.  This '=' sigil will be removed from the symvar value when queried, and will be added to the value when the symvar is set.

That's all there is to it, really.  In practice, git handles these things fine, so they can exist perfectly well in a filesystem.

I'm usually lazy about it, and rely on ls -l to show symvars by name and value.

I have use several different shell scripts to interface with symvars.  The simplest, which I usually call 'symvar', takes a name as the first argument, and if there are no more arguments, it outputs the stored value to stdout and returns true.  If the symvar doesn't exist, the utility returns false.

If more arguments are provided, they will be used for the symvar value, but only if the symvar doesn't already exist.  The shell may do things like compressing spaces (from many down to one space), so the second argument can be quoted to ensure that the stored value is a correct copy of the intended value.

If the symvar does exist and a value argument is provided, the shell utility requires that and option, e.g., -f or --force, is also provided, and with that, and existing symvar value can be overwritten.

My favorite symvar utility was one that my son helped me write in Haskell.  I think it might be a query-only version, and I really don't understand Haskell enough to add the setting or option-checking code.

I ought to write a symvar utility in both go and rust, just to see about doing it.

The only CS person that I've talked to about this thought it was absurd, and I've never pursued encouraging its use.  But I've been using it for at least 15 years, I think, and find it pretty good to use.  

I guess a basic downside is that it is inefficient of computer resources when compared to a file in the filesystem, e.g., perhaps one with lines of tag : value pairs.  But I don't really care about that.  Symvars allow me to treat the filesystem as an application space, with visible named variables and associated values, just by using the ls -l command.

What else... I use '=' as the necessary prefix sigil to denote a value symvar value, but conceivably other sigils could be used, perhaps with special meanings.   Maybe '#' could be used to stored numbers.  I guess I'm not really interested in that, as it would just be additional conventions stacked on top of each other.
