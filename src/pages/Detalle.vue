<script setup>
import HeaderOne from "../components/header/HeaderOne.vue";
import BreadCrumbOne from "../components/common/BreadCrumbOne.vue";
import BlogSidebarOne from "../components/sidebar/BlogSidebarOne.vue";
import CTAOne from "../components/cta/CTAOne.vue";
import FooterOne from "../components/footer/FooterOne.vue";
import blogData from "../data/blog.json";
import { useRoute } from "vue-router";
import CryptoJS from "crypto-js";
import {
    getInstitucion,
    getPublicaciones,
    getGacetas,
    getVideos,
    getEventos,
} from "../api/institucionAPI";
import { useQuery } from "vue-query";
import { CATEGORIAS } from "../types/types";
import ObtenerFraseRandom from "../utils/RandomFrase";
import VuePdfEmbed from "vue-pdf-embed";
import ConfigColorIcon from "../utils/ConfigColorIcon"
import { ref, watch, onMounted } from "vue";

const clave_encryptacion = import.meta.env.VITE_APP_ENCRYPT
const dencrypted = (id) => {
    const bytes = CryptoJS.AES.decrypt(id, clave_encryptacion);
    const decryptedData = decodeURIComponent(bytes.toString(CryptoJS.enc.Utf8));
    return decryptedData;
};

// obtener datos de la url ----------------------------------------------
const route = useRoute();
var categoria = ref(route.params.categoria);
var id = ref(parseInt(dencrypted(route.params.id)));
var registro = ref({})

// Función para crear contenido estático
const crearContenidoEstatico = () => {
    // Array de contenido estático
    const contenidoEstatico = [
        {
            gaceta_id: 99999,
            gaceta_titulo: "AUDITORIA RESUMEN EJECUTIVO 039/2025",
            gaceta_fecha: "2025-12-01T00:00:00-04:00",
            gaceta_estado: 1,
            gaceta_tipo: "AUDITORIA",
            gaceta_documento: "/stc/audit/UPEA.DAI.INF.N° 39-2025 - RESUMEN EJECUTIVO.pdf",
            esContenidoEstatico: true,
            esGuia: true,
            descripcion: `
                <div class="descarga-pdf text-center py-4">
                    <div class="icono-descarga mb-3">
                        <i class="icon-file-pdf" style="font-size: 3rem; color: #dc3545;"></i>
                    </div>
                    <h5 class="mb-3">AUDITORIA RESUMEN EJECUTIVO 039/2025</h5>
                    <a href="/stc/audit/UPEA.DAI.INF.N° 39-2025 - RESUMEN EJECUTIVO.pdf" 
                       download="AUDITORIA_RESUMEN_039_2025.pdf" 
                       class="btn btn-danger btn-lg px-5 py-3">
                       <i class="icon-download me-2"></i> DESCARGAR AHORA
                    </a>
                    <p class="text-muted mt-3">
                        <small>Tamaño: ~2MB • Formato: PDF</small>
                    </p>
                </div>
            `
        },
        {
            gaceta_id: 99998,
            gaceta_titulo: "AUDITORIA RESUMEN EJECUTIVO 028/2025",
            gaceta_fecha: "2025-12-02T00:00:00-04:00",
            gaceta_estado: 1,
            gaceta_tipo: "Auditoria",
            gaceta_documento: "/stc/audit/RESUMEN EJECUTIVO UPEA.DAI.INF.N°028-2025.pdf",
            esContenidoEstatico: true,
            esManual: true,
            descripcion: `
                <div class="descarga-pdf text-center py-4">
                    <div class="icono-descarga mb-3">
                        <i class="icon-file-pdf" style="font-size: 3rem; color: #0d6efd;"></i>
                    </div>
                    <h5 class="mb-3">AUDITORIA RESUMEN EJECUTIVO 028/2025</h5>
                    <a href="/stc/audit/RESUMEN EJECUTIVO UPEA.DAI.INF.N°028-2025.pdf"
                       download="MANUAL_PROCEDIMIENTOS.pdf" 
                       class="btn btn-primary btn-lg px-5 py-3">
                       <i class="icon-download me-2"></i> DESCARGAR AHORA
                    </a>
                    <p class="text-muted mt-3">
                        <small>Tamaño: ~3MB • Formato: PDF</small>
                    </p>
                </div>
            `
        }
    ];

    // Buscar por ID y categoría
    return contenidoEstatico.find(item =>
        item.gaceta_id === id.value &&
        (categoria.value === CATEGORIAS.AUDITORIAS || categoria.value === CATEGORIAS.GACETAS)
    ) || null;
};

// carga de informacion de la api ---------------------------------------
const { isLoading: isLoadingInstitucion, data: institucion } = useQuery(
    "institucion",
    getInstitucion
);
const { isLoading: isLoadingPublicaciones, data: publicaciones } = useQuery(
    "publicaciones",
    getPublicaciones
);
const { isLoading: isLoadingEventos, data: eventos } = useQuery("eventos", getEventos);
const { isLoading: isLoadingVideos, data: videos } = useQuery("videos", getVideos);
const { isLoading: isLoadingGacetas, data: gacetas } = useQuery("gacetas", getGacetas);

const formatearFecha = (fechaString) => {
    const fecha = new Date(fechaString);
    const meses = ["enero", "febrero", "marzo", "abril", "mayo", "junio", "julio",
        "agosto", "septiembre", "octubre", "noviembre", "diciembre"];
    const día = fecha.getDate();
    const mes = meses[fecha.getMonth()];
    const año = fecha.getFullYear();
    return `${día} de ${mes} de ${año}`;
};

const api = import.meta.env.VITE_APP_ROOT_API;
const frase = ObtenerFraseRandom();

const getPublicacionOne = (publicaciones, id) => {
    return publicaciones.find((e) => e.publicaciones_id === id);
};

const getEventoOne = (eventos, id) => {
    return eventos.find((e) => e.evento_id === id);
};

const getGacetaOne = (gacetas, id) => {
    return gacetas.find((e) => e.gaceta_id === id);
};

const getVideoOne = (videos, id) => {
    return videos.find((e) => e.video_id === id);
};

const getRecurso = () => {
    // PRIMERO: Verificar si es contenido estático
    const contenidoEstatico = crearContenidoEstatico();
    if (contenidoEstatico) {
        registro.value = contenidoEstatico;
        return;
    }

    // SEGUNDO: Buscar en las APIs correspondientes
    if (categoria.value === CATEGORIAS.PUBLICACIONES ||
        categoria.value === CATEGORIAS.SERVICIOS ||
        categoria.value === CATEGORIAS.NOTICIAS) {
        registro.value = getPublicacionOne(publicaciones.value || [], id.value);
    } else if (categoria.value === CATEGORIAS.GACETAS ||
        categoria.value === CATEGORIAS.AUDITORIAS) {
        registro.value = getGacetaOne(gacetas.value || [], id.value);
    } else if (categoria.value === CATEGORIAS.EVENTOS) {
        registro.value = getEventoOne(eventos.value || [], id.value);
    } else if (categoria.value === CATEGORIAS.VIDEOS) {
        registro.value = getVideoOne(videos.value || [], id.value);
    }
};

// Watcher para actualizar cuando cambian los datos o la ruta
watch(
    () => [categoria.value, id.value, publicaciones.value, gacetas.value, eventos.value, videos.value],
    () => {
        if (publicaciones.value && gacetas.value && eventos.value && videos.value) {
            getRecurso();
        }
    },
    { immediate: true }
);

// Watcher para cambios en la ruta
watch(
    () => [route.params.categoria, route.params.id],
    ([newCategoria, newId]) => {
        categoria.value = newCategoria;
        id.value = parseInt(dencrypted(newId));
    }
);
</script>

<template>
    <div id="main-wrapper" class="main-wrapper" v-if="
        !isLoadingInstitucion &&
        !isLoadingPublicaciones &&
        !isLoadingGacetas &&
        !isLoadingEventos &&
        !isLoadingVideos
    ">
        {{ ConfigColorIcon(institucion, categoria) }}

        <HeaderOne :institucion="institucion" />
        <BreadCrumbOne :pageTitle="categoria" :title="categoria" :institucion="institucion" />

        <div class="blog-details-area section-gap-equal">
            <div class="container">
                <div class="row row--30">
                    <div class="col-lg-8">
                        <!-- PUBLICACIONES, NOTICIAS Y SERVICIOS -->
                        <div class="blog-details-content" v-if="
                            (categoria === CATEGORIAS.PUBLICACIONES ||
                                categoria === CATEGORIAS.NOTICIAS ||
                                categoria === CATEGORIAS.SERVICIOS) &&
                            registro != null
                        ">
                            <div class="entry-content">
                                <span class="category">{{ categoria }} | UPEA</span>
                                <h3 class="title">{{ registro.publicaciones_titulo }}</h3>
                                <ul class="blog-meta">
                                    <li><i class="icon-27"></i>{{ formatearFecha(registro.publicaciones_fecha) }}</li>
                                    <li><i class="icon-28"></i>{{ registro.publicaciones_autor || 'UPEA' }}</li>
                                </ul>
                                <div class="thumbnail" v-if="registro.publicaciones_imagen">
                                    <img :src="`${api}/Publicaciones/${registro.publicaciones_imagen}`" alt="Imagen"
                                        style="width: 100%; border-radius: 5px;" />
                                </div>
                                <div class="content" v-if="registro.publicaciones_descripcion"
                                    v-html="registro.publicaciones_descripcion"></div>
                            </div>
                            <hr />
                            <h5>INFORMACIÓN ADICIONAL</h5>
                            <hr />
                            <ul>
                                <li><b>Fecha:</b> {{ formatearFecha(registro.publicaciones_fecha) }}</li>
                                <li><b>Tipo:</b> {{ categoria }}</li>
                                <li v-if="registro.publicaciones_autor"><b>Autor:</b> {{ registro.publicaciones_autor }}
                                </li>
                                <li v-if="registro.publicaciones_referencia"><b>Referencia:</b> {{
                                    registro.publicaciones_referencia }}</li>
                            </ul>
                        </div>

                        <!-- EVENTOS -->
                        <div class="blog-details-content" v-if="categoria === CATEGORIAS.EVENTOS && registro != null">
                            <div class="entry-content">
                                <span class="category">{{ categoria }} | UPEA</span>
                                <h3 class="title">{{ registro.evento_titulo }}</h3>
                                <ul class="blog-meta">
                                    <li><i class="icon-27"></i>{{ formatearFecha(registro.evento_fecha) }}</li>
                                    <li><i class="icon-28"></i>{{ registro.evento_lugar || 'UPEA' }}</li>
                                </ul>
                                <div class="thumbnail" v-if="registro.evento_imagen">
                                    <img :src="`${api}/Eventos/${registro.evento_imagen}`" alt="Imagen del evento"
                                        style="width: 100%; border-radius: 5px;" />
                                </div>
                                <div class="content" v-if="registro.evento_descripcion"
                                    v-html="registro.evento_descripcion"></div>
                            </div>
                            <hr />
                            <h5>DETALLES DEL EVENTO</h5>
                            <hr />
                            <ul>
                                <li><b>Fecha:</b> {{ formatearFecha(registro.evento_fecha) }}</li>
                                <li v-if="registro.evento_lugar"><b>Lugar:</b> {{ registro.evento_lugar }}</li>
                                <li v-if="registro.evento_hora"><b>Hora:</b> {{ registro.evento_hora }}</li>
                                <li v-if="registro.evento_organizador"><b>Organizador:</b> {{
                                    registro.evento_organizador }}</li>
                            </ul>
                        </div>

                        <!-- VIDEOS -->
                        <div class="blog-details-content" v-if="categoria === CATEGORIAS.VIDEOS && registro != null">
                            <div class="entry-content">
                                <span class="category">{{ categoria }} | UPEA</span>
                                <h3 class="title">{{ registro.video_titulo }}</h3>
                                <ul class="blog-meta">
                                    <li><i class="icon-27"></i>{{ formatearFecha(registro.video_fecha) }}</li>
                                    <li><i class="icon-28"></i>UPEA TV</li>
                                </ul>
                                <div class="thumbnail">
                                    <iframe :src="registro.video_enlace" frameborder="0" allowfullscreen
                                        style="width: 100%; height: 400px; border-radius: 5px;">
                                    </iframe>
                                </div>
                                <div class="content" v-if="registro.video_descripcion"
                                    v-html="registro.video_descripcion"></div>
                            </div>
                            <hr />
                            <h5>INFORMACIÓN DEL VIDEO</h5>
                            <hr />
                            <ul>
                                <li><b>Fecha de publicación:</b> {{ formatearFecha(registro.video_fecha) }}</li>
                                <li v-if="registro.video_duracion"><b>Duración:</b> {{ registro.video_duracion }}</li>
                                <li v-if="registro.video_canal"><b>Canal:</b> {{ registro.video_canal }}</li>
                            </ul>
                        </div>

                        <!-- GACETAS Y AUDITORÍAS (CON CONTENIDO ESTÁTICO) -->
                        <div class="blog-details-content" v-if="
                            (categoria === CATEGORIAS.GACETAS || categoria === CATEGORIAS.AUDITORIAS) &&
                            registro != null
                        ">
                            <div class="entry-content">
                                <span class="category">{{ categoria }} | UPEA</span>
                                <h3 class="title">{{ registro.gaceta_titulo }}</h3>
                                <ul class="blog-meta">
                                    <li><i class="icon-27"></i>{{ formatearFecha(registro.gaceta_fecha) }}</li>
                                </ul>
                                <div class="thumbnail">
                                    <vue-pdf-embed :source="registro.esContenidoEstatico
                                        ? registro.gaceta_documento
                                        : `${api}/Gaceta/${registro.gaceta_documento}`" :page="1" />
                                </div>
                            </div>
                            <hr />
                            <h5>DESCRIPCIÓN</h5>
                            <hr />

                            <!-- CONTENIDO ESTÁTICO: mostrar descripción HTML -->
                            <div v-if="registro.esContenidoEstatico" v-html="registro.descripcion"></div>

                            <!-- CONTENIDO REAL: mostrar botón de descarga -->
                            <div v-else>
                                <a :href="`${api}/Gaceta/${registro.gaceta_documento}`" class="edu-btn btn-medium"
                                    target="_blank">
                                    Descargar PDF
                                </a>
                            </div>

                            <hr />
                            <h5>DATOS</h5>
                            <hr />
                            <ul>
                                <li><b>Fecha:</b> {{ formatearFecha(registro.gaceta_fecha) }}</li>
                                <li v-if="registro.esContenidoEstatico">
                                    <b>Tipo:</b> Auditoria
                                </li>
                                <li v-else>
                                    <b>Tipo:</b> {{ registro.gaceta_tipo }}
                                </li>
                            </ul>
                        </div>

                        <!-- MENSAJE CUANDO NO SE ENCUENTRA EL REGISTRO -->
                        <div class="blog-details-content text-center py-5" v-if="!registro">
                            <div class="alert alert-warning">
                                <h4><i class="icon-56"></i> Contenido no encontrado</h4>
                                <p>El {{ categoria.toLowerCase() }} que buscas no está disponible o ha sido eliminado.
                                </p>
                                <router-link to="/" class="edu-btn btn-medium mt-3">
                                    Volver al inicio
                                </router-link>
                            </div>
                        </div>

                        <div class="blog-author">
                            <div style="display: flex; justify-content: center; align-items: center;">
                                <img :src="`${api}/InstitucionUpea/${institucion.institucion_logo}`"
                                    style="width: 100px; height: 100px" alt="Author Images" />
                            </div>
                            <div class="author-content">
                                <h5 class="title">UPEA</h5>
                                <p>{{ frase }}</p>
                                <ul class="social-share icon-transparent">
                                    <li><a :href="institucion.institucion_facebook" target="_blank">
                                            <i class="icon-facebook"></i></a></li>
                                    <li><a :href="institucion.institucion_twitter" target="_blank">
                                            <i class="icon-twitter"></i></a></li>
                                    <li><a :href="institucion.institucion_youtube" target="_blank">
                                            <i class="icon-youtube"></i></a></li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <div class="col-lg-4">
                        <BlogSidebarOne :blogItems="blogData.blogs" :categories="blogData.categories"
                            :archives="blogData.archives" :tags="blogData.tags" :publicaciones="publicaciones"
                            :gacetas="gacetas" :videos="videos" :eventos="eventos" :categoria="categoria"
                            :institucion="institucion" />
                    </div>
                </div>
            </div>
        </div>

        <CTAOne :institucion="institucion" />
        <FooterOne :institucion="institucion" />
    </div>
</template>