<script setup>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import PageSection from './components/PageSection.vue'
import ItemList from './components/ItemList.vue'
import pets from './pets.js'
const page = location.pathname.split('/').pop() || 'index.html'
const cats = pets.filter(pet => pet.species === 'кошка')
const dogs = pets.filter(pet => pet.species === 'собака')
const available = pets.filter(pet => !pet.isAdopted)
</script>
<template>
<div class="page">
<AppHeader :page="page" />
<a class="donate-btn page__donate-btn" href="checkout.html"><span class="donate-btn__icon" aria-hidden="true">♥</span> Помочь приюту</a>
<main v-if="page === 'index.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">О нашем приюте</h2>
<p class="section__text">
          Мы верим, что у каждого животного должен быть свой человек. В нашем
          приюте живут собаки и кошки, которые по разным причинам остались без
          хозяев. Мы ухаживаем за ними, кормим, лечим и очень ждем, когда они
          встретят свою семью.
        </p>
<p class="section__text">
          Приют работает с <time datetime="2015">2015 года</time>. Мы забираем
          кошек и собак с улицы, лечим их и ищем новый дом. За всё время дом
          нашли больше 1200 животных.
        </p>
</section>
<section class="section main__section">
<h2 class="section__title">Чем мы занимаемся</h2>
<div class="info-list section__info-list">
<article class="info-card info-list__item">
<h3 class="info-card__title">Спасение животных</h3>
<p class="info-card__text">
              Забираем животных с улицы, лечим травмы и социализируем.
            </p>
</article>
<article class="info-card info-list__item">
<h3 class="info-card__title">Поиск дома</h3>
<p class="info-card__text">
              Общаемся с людьми, которые хотят забрать питомца, и заключаем
              договор.
            </p>
</article>
<article class="info-card info-list__item">
<h3 class="info-card__title">Просвещение</h3>
<p class="info-card__text">
              Рассказываем, как правильно обращаться с животными и ухаживать за
              ними.
            </p>
</article>
</div>
</section>
<section class="section main__section">
<h2 class="section__title">Куда перейти</h2>
<ul class="nav-guide section__list">
<li class="nav-guide__item">
<a class="nav-guide__link" href="catalog.html">Каталог питомцев</a>
            — тут все животные
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="detail.html">Карточка питомца</a> —
            подробно про одного
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="collection.html">Хочу забрать</a> —
            ваш список выбранных
          </li>
<li class="nav-guide__item">
<a class="nav-guide__link" href="checkout.html">Анкета опекуна</a> —
            форма для желающих
          </li>
</ul>
</section>
</main>
<main v-if="page === 'catalog.html'" class="main page__main">
    <PageSection>
      <template #header><h2 class="section__title">Наши питомцы</h2></template>
      <p class="section__text">Здесь представлены питомцы приюта и животные, которые уже нашли дом.</p>
      <div class="category section__category"><h3 class="category__title">Кошки</h3><ItemList :items="cats" /></div>
      <div class="category section__category"><h3 class="category__title">Собаки</h3><ItemList :items="dogs" /></div>
      <template #footer><p class="section__text">Всего питомцев: {{ pets.length }}</p></template>
    </PageSection>
  </main>
<main v-if="page === 'detail.html'" class="main page__main">
<article class="pet-profile main__profile">
<h2 class="pet-profile__title">Мурка</h2>
<figure class="pet-profile__figure">
<img alt="Кошка Мурка, трёхцветная, сидит на подоконнике" class="pet-profile__image" src="/img/img2.webp"/>
<figcaption class="pet-profile__caption">
            Мурка, 2 года, трёхцветная кошка
          </figcaption>
</figure>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Описание</h3>
<p class="section__text">
            Мурка, 2 года, трёхцветная кошка Мурка — добрая и контактная кошка.
            Ей 2 года. Она любит играть с бантиками и спать на мягком пледе.
            Мурка ищет заботливых хозяев, которые будут её любить и баловать.
            Если вы хотите подарить дом этой трёхцветной малышке, приходите
            знакомиться! в <time datetime="2025-03">марте 2025 года</time>. Её
            нашли в подвале дома. Она быстро привыкла, ходит в лоток, точит
            когти о когтеточку.
          </p>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Характеристики</h3>
<div class="table-wrap">
<table class="data-table section__table">
<caption class="data-table__caption">
                Основные данные о питомце
              </caption>
<thead class="data-table__head">
<tr class="data-table__row">
<th class="data-table__th" scope="col">Параметр</th>
<th class="data-table__th" scope="col">Значение</th>
</tr>
</thead>
<tbody class="data-table__body">
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вид
                  </th>
<td class="data-table__td">Кошка</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Возраст
                  </th>
<td class="data-table__td">2 года</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Пол
                  </th>
<td class="data-table__td">Женский</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Окрас
                  </th>
<td class="data-table__td">Трёхцветный</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вес
                  </th>
<td class="data-table__td">3,8 кг</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Стерилизация
                  </th>
<td class="data-table__td">Да</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Вакцинация
                  </th>
<td class="data-table__td">Полный курс</td>
</tr>
<tr class="data-table__row">
<th class="data-table__th data-table__th_row" scope="row">
                    Статус
                  </th>
<td class="data-table__td">Ищет дом</td>
</tr>
</tbody>
<tfoot class="data-table__foot">
<tr class="data-table__row">
<td class="data-table__td data-table__td_footer" colspan="2">
                    Актуально на <time datetime="2026-02-01">01.02.2026</time>
</td>
</tr>
</tfoot>
</table>
</div>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Ещё фотографии</h3>
<div class="pet-profile__gallery">
<figure class="pet-profile__figure pet-profile__figure_gallery">
<img alt="Мурка играет с игрушечной мышкой" class="pet-profile__image pet-profile__image_thumb" src="/img/img5.webp"/>
<figcaption class="pet-profile__caption">
                Мурка играет с игрушкой
              </figcaption>
</figure>
<figure class="pet-profile__figure pet-profile__figure_gallery">
<img alt="Мурка спит на кресле, свернувшись клубком" class="pet-profile__image pet-profile__image_thumb" src="/img/img6.webp"/>
<figcaption class="pet-profile__caption">
                Мурка отдыхает на кресле
              </figcaption>
</figure>
</div>
</section>
<section class="section pet-profile__section">
<h3 class="section__subtitle">Хотите забрать?</h3>
<div class="pet-profile__actions">
<a class="button button_primary" href="checkout.html">Заполнить анкету опекуна</a>
<a class="button button_secondary" href="collection.html">Добавить в список «Хочу забрать»</a>
</div>
</section>
</article>
</main>
<main v-if="page === 'collection.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">Список «Хочу забрать»</h2>
<p class="section__text">
          Тут животные, которых вы добавили в избранное.
        </p>
<div class="table-wrap">
<table class="data-table section__table">
<caption class="data-table__caption">
              Выбранные питомцы
            </caption>
<thead class="data-table__head">
<tr class="data-table__row">
<th class="data-table__th" scope="col">Вид</th>
<th class="data-table__th" scope="col">Кличка</th>
<th class="data-table__th" scope="col">Возраст</th>
<th class="data-table__th" scope="col">Действие</th>
</tr>
</thead>
<tbody class="data-table__body" id="favorites"></tbody>
<tfoot class="data-table__foot">
<tr class="data-table__row">
<td class="data-table__td data-table__td_footer" colspan="4">
<span id="favorite-count"></span>
</td>
</tr>
</tfoot>
</table>
</div>
</section>
<section class="section main__section">
<h3 class="section__subtitle">Отправленные анкеты</h3>
<ul id="applications"><li>Анкет пока нет.</li></ul>
</section>
</main>
<main v-if="page === 'checkout.html'" class="main page__main">
<section class="section main__section">
<h2 class="section__title">Анкета опекуна</h2>
<p class="section__text">Заполните форму, чтобы забрать питомца. Поля со звёздочкой (*) обязательные.</p>
<form action="#" class="form section__form" id="guardian-form" method="post">
<fieldset class="form__fieldset">
<legend class="form__legend">Контактные данные</legend>
<div class="form__row">
<label class="form__label" for="fio">ФИО *</label>
<input class="form__input" id="fio" maxlength="100" minlength="3" name="fio" required="" type="text"/>
</div>
<div class="form__row">
<label class="form__label" for="tel">Телефон *</label>
<input class="form__input" id="tel" name="telefon" pattern="\+7[0-9]{10}" placeholder="+79991234567" required="" type="tel"/>
</div>
<div class="form__row">
<label class="form__label" for="mail">Email *</label>
<input class="form__input" id="mail" name="email" required="" type="email"/>
</div>
</fieldset>
<fieldset class="form__fieldset">
<legend class="form__legend">Условия содержания</legend>
<div aria-labelledby="housing-label" class="form__row" role="radiogroup">
<span class="form__label" id="housing-label">Наличие своей жилплощади *</span>
<div class="form__radio-group">
<label class="form__radio-item" for="svoe">
<input class="form__radio" id="svoe" name="jilye" required="" type="radio" value="svoe"/>
<span>Своё жильё</span>
</label>
<label class="form__radio-item" for="arenda">
<input class="form__radio" id="arenda" name="jilye" type="radio" value="arenda"/>
<span>Арендованное</span>
</label>
<label class="form__radio-item" for="net">
<input class="form__radio" id="net" name="jilye" type="radio" value="net"/>
<span>Нет постоянного</span>
</label>
</div>
</div>
<div class="form__row">
<label class="form__label" for="jivotnye">Есть ли другие животные?</label>
<select class="form__select" id="jivotnye" name="drugie_jivotnye">
<option value="net">Нет</option>
<option value="koshka">Есть кошка</option>
<option value="sobaka">Есть собака</option>
<option value="oba">И кошка и собака</option>
</select>
</div>
</fieldset>
<fieldset class="form__fieldset">
<legend class="form__legend">Опыт и пожелания</legend>
<div class="form__row">
<label class="form__label" for="opyt">Опишите ваш опыт содержания животных *</label>
<textarea class="form__textarea" id="opyt" minlength="20" name="opyt" placeholder="Lorem ipsum dolor sit amet..." required="" rows="5"></textarea>
</div>
<div class="form__row">
<label class="form__label" for="pitomec">Какого питомца хотите?</label>
<select class="form__select" id="pitomec" name="pitomec" required=""><option v-for="pet in available" :key="pet.id" :value="pet.id">{{ pet.name }}</option></select>
</div>
<div class="form__row">
<label class="form__label" for="data">Дата визита в приют</label>
<input class="form__input" id="data" min="2026-01-01" name="data_vizita" type="date"/>
</div>
<div class="form__row">
<label class="form__checkbox-item" for="soglasie">
<input class="form__checkbox" id="soglasie" name="soglasie" required="" type="checkbox"/>
<span>Я согласен(на) с правилами приюта и обработкой персональных данных *</span>
</label>
</div>
</fieldset>
<div class="form__buttons">
<button class="button button_primary" disabled="" type="submit">Отправить анкету</button>
<button class="button button_secondary" type="reset">Очистить</button>
</div>
</form>
<p id="form-message" role="status"></p>
</section>
</main>
<aside v-if="page === 'index.html'" aria-label="Информация для волонтёров" class="aside page__aside">
<h2 class="aside__title">Волонтёрам</h2>
<p class="aside__text">
        Нам нужны волонтёры: выгул собак, уборка вольеров, фотосъёмка. Пишите
        сюда:
        <a class="aside__link" href="mailto:volunteer@verny-drug.ru">volunteer@verny-drug.ru</a>
</p>
</aside>
<aside v-if="page === 'catalog.html'" aria-label="Полезный совет" class="aside page__aside">
<h2 class="aside__title">Совет</h2>
<p class="aside__text">
        Перед тем как забрать животное, лучше приехать в приют
        и познакомиться с ним лично.
    </p>
</aside>
<aside v-if="page === 'detail.html'" aria-label="Контакты куратора" class="aside page__aside">
<h3 class="aside__title">Куратор</h3>
<p class="aside__text">Волонтёр Анна</p>
<address class="aside__contacts">
        Телефон:
        <a class="aside__link" href="tel:+79990001122">+7 (999) 000-11-22</a>
</address>
</aside>
<aside v-if="page === 'collection.html'" aria-label="Памятка по документам" class="aside page__aside">
<h2 class="aside__title">Документы</h2>
<p class="aside__text">
        Для оформления договора ответственного содержания понадобится паспорт.
      </p>
</aside>
<aside v-if="page === 'checkout.html'" aria-label="Порядок рассмотрения анкеты" class="aside page__aside">
<h3 class="aside__title">Что дальше?</h3>
<p class="aside__text">
        После отправки анкеты с вами свяжется куратор в течение двух рабочих дней.
        Решение принимается после личного знакомства с животным.
    </p>
</aside>
<AppFooter />
</div>
</template>
