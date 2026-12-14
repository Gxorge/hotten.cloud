<script lang="ts">
    import { HeroTitle, BackBreadcrum } from '@gxorge/gweb';
    import { page } from '$app/state';
</script>    

<HeroTitle title="Something has gone wrong" subtitle="Error code {page.status}"/>
<section class="gweb-text-layout">
    <div class="content">
        <BackBreadcrum/>
        <br>
        <p class="gweb-link-black">
            There was an error loading this page with the status code {page.status}. If you believe this is a mistake, <a href="mailto:hello@hottentechnology.com">please get in touch.</a>
        </p>
    </div>
</section>