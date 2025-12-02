<script setup>
import { CATEGORIAS } from "../../types/types";
import VuePdfEmbed from "vue-pdf-embed";
import CryptoJS from "crypto-js";
import { computed } from 'vue';

const { categoria, extraClass, item } = defineProps(["categoria", "extraClass", "item"]);

const api = import.meta.env.VITE_APP_ROOT_API;
const esContenidoEstatico = item.esContenidoEstatico || item.esGuia || false;

// Computar la ruta del PDF según tipo
const pdfSource = computed(() => {
    if (categoria === CATEGORIAS.GACETAS || categoria === CATEGORIAS.AUDITORIAS) {
        if (esContenidoEstatico) {
            // Para contenido estático: desde public/ (añadir / al inicio)
            return item.gaceta_documento.startsWith('/')
                ? item.gaceta_documento
                : `/${item.gaceta_documento}`;
        } else {
            // Para contenido de API: desde la API
            return `${api}/Gaceta/${item.gaceta_documento}`;
        }
    }
    return '';
});

const formatearFecha = (fechaString) => {
    const fecha = new Date(fechaString);
    const meses = ["enero", "febrero", "marzo", "abril", "mayo", "junio", "julio",
        "agosto", "septiembre", "octubre", "noviembre", "diciembre"];
    const día = fecha.getDate();
    const mes = meses[fecha.getMonth()];
    const año = fecha.getFullYear();
    return `${día} de ${mes} de ${año}`;
};

const clave_encrypted = import.meta.env.VITE_APP_ENCRYPT
const encrypted = (id) => {
    const encryptedData = CryptoJS.AES.encrypt(id.toString(), clave_encrypted).toString();
    const encodedData = encodeURIComponent(encryptedData);
    return encodedData;
};
</script>

<template>
    <div class="edu-course course-style-3" :class="extraClass" v-if="
        categoria === CATEGORIAS.PUBLICACIONES ||
        categoria === CATEGORIAS.SERVICIOS ||
        categoria === CATEGORIAS.NOTICIAS
    ">
        <div class="inner">
            <div class="thumbnail">
                <router-link :to="`/Detalle/${categoria}/${encrypted(item.publicaciones_id)}`">
                    <img :src="`${api}/Publicaciones/${item.publicaciones_imagen}`" alt="imagen" />
                </router-link>
                <div class="time-top">
                    <span class="duration">{{ categoria }}</span>
                </div>
            </div>
            <div class="content">
                <span class="course-level">UPEA | {{ categoria }}</span>
                <h5 class="title">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.publicaciones_id)}`">
                        {{ item.publicaciones_titulo }}
                    </router-link>
                </h5>
                <p>{{ formatearFecha(item.publicaciones_fecha) }}</p>
                <div class="course-rating">
                    <div class="rating">
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                    </div>
                </div>
                <div class="read-more-btn">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.publicaciones_id)}`"
                        class="edu-btn btn-small btn-secondary">Mas Detalles <i class="icon-4"></i></router-link>
                </div>
            </div>
        </div>
    </div>

    <div class="edu-course course-style-3" :class="extraClass" v-if="categoria === CATEGORIAS.EVENTOS">
        <div class="inner">
            <div class="thumbnail">
                <router-link :to="`/Detalle/${categoria}/${encrypted(item.evento_id)}`">
                    <img :src="`${api}/Eventos/${item.evento_imagen}`" alt="imagen" />
                </router-link>
                <div class="time-top">
                    <span class="duration">{{ categoria }}</span>
                </div>
            </div>
            <div class="content">
                <span class="course-level">UPEA | EVENTOS</span>
                <h5 class="title">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.evento_id)}`">
                        {{ item.evento_titulo }}
                    </router-link>
                </h5>
                <p>{{ formatearFecha(item.evento_fecha) }}</p>
                <div class="course-rating">
                    <div class="rating">
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                    </div>
                </div>
                <div class="read-more-btn">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.evento_id)}`"
                        class="edu-btn btn-small btn-secondary">Mas Detalles <i class="icon-4"></i></router-link>
                </div>
            </div>
        </div>
    </div>

    <div class="edu-course course-style-3" :class="extraClass" v-if="categoria === CATEGORIAS.VIDEOS">
        <div class="inner">
            <div class="thumbnail">
                <iframe :src="item.video_enlace" frameborder="0"
                    style="border-radius: 5px; width: 100%; height: 250px" />
                <div class="time-top">
                    <span class="duration">{{ categoria }}</span>
                </div>
            </div>
            <div class="content">
                <span class="course-level">UPEA | {{ categoria }}</span>
                <h5 class="title">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.video_id)}`">
                        {{ item.video_titulo }}
                    </router-link>
                </h5>
                <p>Universidad Publica de El Alto</p>
                <div class="course-rating">
                    <div class="rating">
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                    </div>
                </div>
                <div class="read-more-btn">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.video_id)}`"
                        class="edu-btn btn-small btn-secondary">Mas Detalles <i class="icon-4"></i></router-link>
                </div>
            </div>
        </div>
    </div>

    <div class="edu-course course-style-3" :class="extraClass"
        v-if="categoria === CATEGORIAS.GACETAS || categoria === CATEGORIAS.AUDITORIAS">
        <div class="inner" :class="{ 'contenido-estatico': esContenidoEstatico }">
            <div class="thumbnail">
                <router-link :to="`/Detalle/${categoria}/${encrypted(item.gaceta_id)}`">
                    <!-- Usar pdfSource computada -->
                    <vue-pdf-embed :source="pdfSource" :page="1" />
                </router-link>
                <div class="time-top">
                    <span class="duration">{{ categoria }}</span>
                </div>
            </div>
            <div class="content">
                <span class="course-level">UPEA | {{ categoria }}</span>
                <h5 class="title">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.gaceta_id)}`">
                        {{ item.gaceta_titulo }}
                    </router-link>
                </h5>
                <p>{{ formatearFecha(item.gaceta_fecha) }}</p>
                <div class="course-rating">
                    <div class="rating">
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                        <i class="icon-23"></i>
                    </div>
                </div>
                <div class="read-more-btn">
                    <router-link :to="`/Detalle/${categoria}/${encrypted(item.gaceta_id)}`"
                        class="edu-btn btn-small btn-secondary">Mas Detalles <i class="icon-4"></i></router-link>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Estilos opcionales para contenido estático */
.contenido-estatico {
    
    background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
}
</style>