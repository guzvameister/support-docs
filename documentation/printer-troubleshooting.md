# Printer troubleshooting

After a customer reports a printer issue, the first and most basic step is to determine the printer's type and status.

The next steps depend on whether the printer is **serial** or **network**.

* Is it turned on?
* Is a serial or network cable plugged into it?
* Is the printer showing a red light next to **Error**?

If it is confirmed that the printer is on, the cable is connected and there is no error, we can continue by running a **self-test**.

A printer self-test is done by turning the printer off, then holding the **FEED** button on the printer while it powers on.

* If the self-test does not print > power drain and try again > if it fails again and ERROR is flashing on printer, replace the printer.
* If the self-test prints > we continue.

The next step is to check the printer status in Aloha. If there is an error message, which one is it?

* `"[printer name] Port Error"`
* `"[printer name] Is Out of Paper"`

are the two most common errors when it comes to an IP printer.

We need to check whether the printer is on the network. We find its IP address by going to `prt.dbf` and checking which address is assigned to it under **net name**.

If no IP address is listed there, it shows which terminal is responsible for that printer. We then go to that terminal: **Control Panel > Printers >** find the printer name **> Printer Properties > 'Ports'**.

The IP address and net name will be listed there. Check whether they are correct. If the printer is not on that IP, it can be reset to factory settings and installed again.

For now, all that matters is that we can **ping** the printer, which shows us that it is on the network.

If we can ping the printer, it is on the correct IP address, it prints a self-test but still does not receive orders from the POS, the next step would be to restart the **Print Spool** service and reboot the terminal.

If that does not help either, L2 support should be involved.

If it is a serial printer, the setup is somewhat harder to troubleshoot.

A serial printer is a remote printer that is plugged by cable directly into the terminal responsible for it. The printer must be plugged into exactly the port assigned to it in the configuration.

The easiest way to troubleshoot a serial printer, if it has power, prints a self-test and shows no errors, is to either bring it directly to the terminal (bypassing the in-wall installation) or swap it with a printer we know works.

It is important to make sure the printer is the same type (restaurants use remote printers that are all the same type) so that the ports and adapters match.

By swapping adapters, cables and the printers' physical locations, we can determine whether the problem is a bad installation or the configuration.

For reference on adapters, see the document [dongles-and-terminals.md](dongles-and-terminals.md).

If the printer is on the network (or confirmed with no errors if it is serial) but still does not print, check **Printer Reroute** in **Manager Functions** on the terminal.

If it is routed correctly but still does not print, and orders are mistakenly being sent to some other printer, check **Item Routing** in **Configuration Center** and whether the item is assigned to the correct **Printer Group**.

More about Item Routing in [item-routing.md](item-routing.md).
