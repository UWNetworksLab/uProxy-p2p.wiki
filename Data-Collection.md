Data Collection Policy
----------------------

Data collection is one of the hardest parts of a project like uProxy. Being able
to collect usage data is incredibly valuable to us for two main reasons. First,
it allows us to justify the effort we spend, by pointing to the amount of usage.
Second, it allows us to learn where users fall off, what experience users are
having with the proxy, where to focus development, and identify bugs.

At the same time, we do not want to spy on you - because that would be sleezy,
and defeats the whole point of uProxy.

To that end, we have adopted the following data collection strategy.

* We will collect recent logs, along with a snapshot of client state when the
'report feedback' functionality in the client is used. userIDs of your contacts
will be masked, but we will treat this data as personally identifying and
erase those logs once they have been investigated by our development team. At a
maximum, these logs will be retained for 3 months.

* We will also ask users to opt-in to report usage statistics. We will take four
precautions with these usage statistics to do right with your data:

  1. All report data will be hidden through a process known as [cloud fronting](https://trac.torproject.org/projects/tor/wiki/doc/meek#Overview),
and will be reported at irregular intervals. Together, these techniques will make
it difficult for a network adversary to use these requests to identify that you
are a uProxy user. The cloud fronting technique is also be used for feedback
submissions.

  2. Usage statistics will be anonymized using the [RAPPOR](https://github.com/willscott/rappor) algorithm. You can
think of this algorithm as randomly flipping a coin and deciding whether to report
your actual usage data, or made up data. It means that we cannot trust any
individual report, but can only learn usage information in aggregate, and that
your report cannot be used to prove anything about your usage of uProxy.

  3. We will ask you to make an informed decision to opt-in to the program when
you first install uProxy. The presented dialog box will present the choice
without bias, and will not act as a 'click-through opt-in' or otherwise attempt
to manipulate your choice.

  4. We will display text indicating you have opt-ed in to data collection
during any interaction you make with uProxy that would affect the statistics
your client reports. This is meant to ensure that you have consented to report
the data, and not an OEM or other user who installed the software.
