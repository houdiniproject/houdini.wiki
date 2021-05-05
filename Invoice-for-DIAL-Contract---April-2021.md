This is an invoice for CommitChange's work on Contract# 2020-12898 for April in the amount of $600 for 8 hours of work.

# Summary of work
Due to other CommitChange priorities, we were able to complete only a small amount of work on this contract during April. We submitted and merged the work on the Transaction object. We expect to have Stripe related transaction objects submitted by the end of May

I've listed the commits below along with a breakdown of the working hours for myself by day.

Thank you,

Eric Schultz


# Table of daily hours

Date	Hours - Eric	
	Billed
April 1	2
	
	$150
April 7
	3
	
	$225
April 12
	3
	
	$225

	
	
	

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00

	
	
	$0.00
Total For Period:	8	0	$600.00

# Commit logs
## Merged commits

commit 2e8821efdfb97f2cde2dfd9de9fef0db4a8b9383
Author: Eric Schultz <eric@commitchange.com>
Date:   Wed Apr 7 16:43:58 2021 -0500

    Initial Transaction and OfflineTransaction support
   
    Co-authored-by: Clarissa Lima Borges <clarissa@commitchange.com>

commit e4e162c4ab35a3cb40bf5bf2b59a4f4449fc5484
Author: Eric Schultz <eric@commitchange.com>
Date:   Wed Apr 7 16:43:58 2021 -0500

    Add enumerable attribute support to Model::Jbuilder::BuilderExpansion with unit tests


commit 83e7c33e45021f483c699a5a5f945271ff28db5e
Author: Eric Schultz <eric@commitchange.com>
Date:   Tue Mar 30 15:35:16 2021 -0500  (actually merged in April)

    Replace raw match with match_houid in a spec


## Unmerged commits on wwahammy/houdini

The relevant log for unmerged changes on wwahammy/houdini (NOTE: these commits might not be valid long term as I will squash a number of them together and rebase on the latest upstream for Houdini):

commit c499d474712bc88affdca40726d93564b8a84397
Author: Eric Schultz <eric@commitchange.com>
Date:   Mon Apr 12 12:43:23 2021 -0500

    Initial offline_transaction_dispute support

commit b2c107e9a1a086559fb5d5cf9aaff773243c8602
Author: Eric Schultz <eric@commitchange.com>
Date:   Thu Jan 21 13:18:39 2021 -0600 (rebased and amended in April)

    Initial Recurrence WIP

commit 2e886bd248fbb44fbdb65cd1bc2e04de45464082 (HEAD -> feature/event-publisher/offline-transaction-refund, origin/feature/event-publisher/offline-transaction-refund)
Author: Eric Schultz <eric@commitchange.com>
Date:   Mon Apr 12 12:26:36 2021 -0500

    Add Initial OfflineTransactionRefund

