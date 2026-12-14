<script lang="ts">
    import '../theme.scss';
    import { Footer } from '@gxorge/gweb';
</script>

<main class="gweb-container">
    <slot />
</main>

<Footer copyright="© 2026 Hotten Technology">
    <a href="https://github.com/Hotten-Cloud/">github</a> &middot;
    <a href="https://hottentechnology.com">hotten technology</a> &middot;
    <a href="/legal">legal</a>
</Footer>
