<script setup lang="ts">
useSeo({
    title: "Delete Account | Believers Sword",
    description:
        "Delete your Believers Sword account in the app or by email without the app, and see which data is removed and which is kept.",
});

defineOgImage("BelieverSwordOg", {
    headline: "Believers Sword",
    title: "Delete Account",
    description: "How to delete your Believers Sword account.",
});
</script>

<template>
    <main class="page-head">
        <div class="container">
            <div class="prose">
            <h1>Delete your account</h1>
            <p class="lede">
                You can delete your Believers Sword account in the app, or ask us to do it by
                email if you no longer have the app. Deletion is permanent.
            </p>

            <h2>Before you delete: cancel your subscription</h2>
            <p>
                Deleting your account does not cancel a paid subscription. Cancel it first,
                or you may keep being charged. Use your
                <a href="https://play.google.com/store/account/subscriptions" target="_blank" rel="noopener noreferrer">Google Play subscriptions</a>
                if you subscribed on Android, or "Payment method &amp; cancel" in the desktop
                or web app if you subscribed there. If you need help, email us.
            </p>

            <h2>Without the app: request by email</h2>
            <ol>
                <li>
                    Email
                    <a href="mailto:me@jenuel.dev?subject=Delete%20my%20Believers%20Sword%20account">me@jenuel.dev</a>
                    from the email address on your account, with the subject
                    "Delete my Believers Sword account".
                </li>
                <li>
                    We may reply to confirm that the account is yours. We then delete it
                    within 30 days and email you when it is done.
                </li>
            </ol>

            <h2>Desktop app</h2>
            <ol>
                <li>
                    Open the profile account page from the top right corner of the app. If
                    you are not logged in, log in first.
                </li>
                <li>
                    In the <strong>Danger Zone</strong> area, select
                    <strong>Delete Account</strong>.
                </li>
            </ol>

            <h2>Mobile app</h2>
            <ol>
                <li>If you are not logged in, log in first.</li>
                <li>Open the menu drawer.</li>
                <li>Select <strong>Account</strong>.</li>
                <li>
                    Scroll down to the <strong>Danger Zone</strong> area and select
                    <strong>Delete Account</strong>.
                </li>
            </ol>

            <h2>What is deleted</h2>
            <ul>
                <li>Your name, username, email address, password, and denomination</li>
                <li>Your profile picture and Hall of Fame entry</li>
                <li>
                    Synced notes, clip notes, highlights, bookmarks, prayer lists, and
                    favorite sermons
                </li>
                <li>Streaks, badges, game scores, and Bible Journey progress</li>
                <li>Your saved devotional answers, feedback, and AI usage history</li>
            </ul>

            <h2>What is kept</h2>
            <ul>
                <li>
                    <strong>Data on your device.</strong> Notes and other study data saved on
                    a phone or computer stay there until you clear the app's data or
                    uninstall it.
                </li>
                <li>
                    <strong>Purchase records.</strong> Google Play, Paddle, and RevenueCat
                    keep transaction records under their own policies and legal duties.
                </li>
                <li>
                    <strong>Backups.</strong> Deleted data may remain in backup copies until
                    those copies are replaced or removed.
                </li>
            </ul>
            <p>
                To delete only some of your data, remove those notes, prayers, or other items
                in the app, or email us. See our
                <a href="/privacy-policy">Privacy Policy</a> for more.
            </p>

            <p>
                Need help? Email <a href="mailto:me@jenuel.dev">me@jenuel.dev</a>.
            </p>
            </div>
        </div>
    </main>
</template>
